# MFA: multi-factor authentication

> Part of **IAM: securing your account** (GeeksforGeeks AWS tutorial, section 2). Notes are in my own words.

> MFA costs nothing, except if you buy a hardware key.

## What it is

A password is one factor: something you **know**. **MFA** asks for a second one: something you **have** (phone, key) or **are** (fingerprint). A stolen password alone is then useless.

**AWS requires MFA for the root user** of every account type: standalone, management and member. If it is not set, you get **14 days** from the first console sign-in to register it. For IAM users you must require it yourself, with a policy.

## Which device

| Type | How it works | Stops phishing? | Note |
|---|---|---|---|
| **Passkey** (synced) | Fingerprint or face on your device; saved in iCloud Keychain, Google, 1Password… | **Yes** | Easiest strong choice |
| **Security key** (YubiKey) | USB or NFC key you touch | **Yes** | One key works for many users and accounts |
| **Authenticator app** (TOTP) | 6-digit code, new every 30 seconds | No | Works with the CLI's `--token-code` |
| **Hardware TOTP token** | Small device with a code | No | Must come from the seller AWS names |
| **SMS** | – | – | **Not available any more** for IAM |

**Why passkeys stop phishing:** a 6-digit code can be typed into a fake page, which passes it on at once. A passkey is tied to the real website address. On a fake domain the browser simply does not offer it.

You can register up to **8 devices** per root user or IAM user. Register **two**: one for daily use and one in a safe place.

## Switch it on

### Root user

*Sign in as root → account menu → Security credentials → Multi-factor authentication → Assign MFA device → Passkey or security key*. Then add the second one.

For companies with Organizations there is a better way: **centrally manage root access** and delete the root credentials of member accounts. No password, nothing to steal.

### Identity Center users

*IAM Identity Center → Settings → Authentication → Configure*: ask for MFA at every sign-in, or when the context changes, and make new users register a device at first sign-in. If your people log in through Okta, Entra ID or Google, set MFA **there**.

### IAM user

Passkeys and security keys: **console only** (*Security credentials → Assign MFA device*). A virtual device also works by CLI:

```bash
ACCOUNT_ID=111122223333
aws iam create-user --user-name notes-asha

aws iam create-virtual-mfa-device --virtual-mfa-device-name notes-asha-phone \
  --outfile qr.png --bootstrap-method QRCodePNG

# scan qr.png with the app, then type two codes that follow each other
aws iam enable-mfa-device --user-name notes-asha \
  --serial-number "arn:aws:iam::$ACCOUNT_ID:mfa/notes-asha-phone" \
  --authentication-code1 123456 --authentication-code2 654321

aws iam list-mfa-devices --user-name notes-asha
```

The QR picture **is the secret**. Delete the file after scanning.

Who has no MFA yet? The credential report (*IAM → Credential report*) has an `mfa_active` column.

## A policy that requires MFA

The idea: without MFA the user may do only what is needed to **set up MFA**. Everything else is denied.

```bash
cat > require-mfa.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SeeMfaDevices",
      "Effect": "Allow",
      "Action": "iam:ListVirtualMFADevices",
      "Resource": "*"
    },
    {
      "Sid": "MakeAVirtualDevice",
      "Effect": "Allow",
      "Action": "iam:CreateVirtualMFADevice",
      "Resource": "arn:aws:iam::*:mfa/*"
    },
    {
      "Sid": "ManageMyOwnMfa",
      "Effect": "Allow",
      "Action": [
        "iam:GetUser",
        "iam:GetMFADevice",
        "iam:ListMFADevices",
        "iam:EnableMFADevice",
        "iam:ResyncMFADevice",
        "iam:DeactivateMFADevice"
      ],
      "Resource": "arn:aws:iam::*:user/${aws:username}"
    },
    {
      "Sid": "NothingElseWithoutMfa",
      "Effect": "Deny",
      "NotAction": [
        "iam:GetUser",
        "iam:ListMFADevices",
        "iam:ListVirtualMFADevices",
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:ResyncMFADevice",
        "sts:GetSessionToken"
      ],
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
    }
  ]
}
EOF

POLICY_ARN=$(aws iam create-policy --policy-name notes-require-mfa \
  --policy-document file://require-mfa.json --query Policy.Arn --output text)
aws iam create-group --group-name notes-mfa-users
aws iam attach-group-policy --group-name notes-mfa-users --policy-arn "$POLICY_ARN"
aws iam add-user-to-group --user-name notes-asha --group-name notes-mfa-users
```

Three details that matter:

- **`BoolIfExists`, not `Bool`.** Calls made with a plain access key have **no** `aws:MultiFactorAuthPresent` key at all. With `Bool` the Deny would not match and the access key would pass. `…IfExists` treats a missing key as a match.
- **`iam:DeactivateMFADevice` is allowed but not in the `NotAction` list.** So removing MFA works only for someone who signed in **with** MFA. Never add it, or `iam:DeleteVirtualMFADevice`, to that list: a thief with the password could then remove the protection.
- **Use it on IAM users only.** Do not attach this Deny to roles that services or federated people use. Their sessions usually don't carry this key, so everything would be blocked.

A user whose first password must be changed also needs `iam:ChangePassword`. Add it to both the Allow and the `NotAction` list if you use that.

### Only for dangerous actions

A softer version: normal work without MFA, but deleting needs MFA from the last hour.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FreshMfaToDelete",
      "Effect": "Deny",
      "Action": ["ec2:TerminateInstances", "rds:DeleteDBInstance", "s3:DeleteBucket"],
      "Resource": "*",
      "Condition": { "NumericGreaterThanIfExists": { "aws:MultiFactorAuthAge": "3600" } }
    }
  ]
}
```

`aws:MultiFactorAuthAge` is the number of seconds since the MFA sign-in.

## MFA with the CLI

**Best way:** `aws login` or `aws sso login`. You sign in through the browser, so every device type works, passkeys too.

**With an access key and an authenticator app** (older set-ups):

```bash
aws sts get-session-token --duration-seconds 3600 \
  --serial-number "arn:aws:iam::$ACCOUNT_ID:mfa/notes-asha-phone" \
  --token-code 123456
```

It returns temporary keys that count as "signed in with MFA". Easier is a role profile, where the CLI asks for the code:

```ini
[profile notes-admin]
role_arn = arn:aws:iam::111122223333:role/notes-admin
source_profile = asha
mfa_serial = arn:aws:iam::111122223333:mfa/notes-asha-phone
region = ap-south-1
```

You **can't** give a passkey or security key to these STS commands. They only take a 6-digit code.

## Lost the device?

| Who | What to do |
|---|---|
| Has a second device | Sign in with it and remove the lost one |
| IAM user | An admin deactivates the device; the user registers a new one |
| Identity Center user | An admin deletes the device in the user's page |
| Root user | Choose the recovery option at sign-in. AWS checks you through the root **email and phone number**, so keep both up to date |

A TOTP device that shows wrong codes usually has a wrong clock. Set the phone to automatic time, or use *Resync*.

An admin removes a virtual device in two steps, `deactivate-mfa-device` and then `delete-virtual-mfa-device`, as in the clean-up below.

## Common mistakes

- **One device only**, and it is the phone you may lose.
- **MFA on root, but root has an access key.** The key works without MFA. Delete it.
- **`Bool` instead of `BoolIfExists`** in the Deny.
- **A QR code or seed saved in a chat or a Drive folder.** Whoever has it can make the codes.
- **Approving a prompt you did not start.**
- **MFA for people, long-lived keys for scripts.** Give scripts a role.

## Clean up

```bash
aws iam remove-user-from-group --user-name notes-asha --group-name notes-mfa-users
aws iam detach-group-policy --group-name notes-mfa-users --policy-arn "$POLICY_ARN"
aws iam delete-group --group-name notes-mfa-users
aws iam delete-policy --policy-arn "$POLICY_ARN"

aws iam deactivate-mfa-device --user-name notes-asha \
  --serial-number "arn:aws:iam::$ACCOUNT_ID:mfa/notes-asha-phone"
aws iam delete-virtual-mfa-device \
  --serial-number "arn:aws:iam::$ACCOUNT_ID:mfa/notes-asha-phone"
aws iam delete-user --user-name notes-asha
rm qr.png require-mfa.json
```

---

← [Denying access to EC2 and EBS](04-deny-access-ec2-ebs.md) | [Section overview](README.md) · [Quick view](notes.md)
