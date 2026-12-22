# SMTP and email records

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## How a mail travels

```text
app or mail program --(587, login)--> your mail service --(25)--> server of the receiver --> mailbox
                                             |                                                  |
                                      DNS: MX of gmail.com?                         read with IMAP or web
```

**SMTP** (Simple Mail Transfer Protocol) **sends** mail. To **read** it, programs use IMAP or POP3.

| Protocol | Job | Port |
|---|---|---|
| **SMTP** | Server to server | 25 |
| **SMTP submission** | App or user to the mail service | **587** (STARTTLS) or **465** (TLS from the start) |
| **IMAP** | Read, mail stays on the server, many devices | 993 (TLS) |
| **POP3** | Download, usually delete on the server | 995 (TLS) |

**STARTTLS** = begin without encryption, then switch to TLS on the same connection.

## The conversation

SMTP is a text dialogue. This tiny server only pretends to be a mail server, so we can watch without sending a real mail:

```bash
cat > fake_smtp.py <<'PY'
import socketserver
class Mail(socketserver.StreamRequestHandler):
    def say(self, text): self.wfile.write((text + "\r\n").encode())
    def handle(self):
        self.say("220 mail.example.test ready")
        data = False
        for raw in self.rfile:
            line = raw.decode().rstrip("\r\n")
            if data:
                if line == ".": data = False; self.say("250 OK, queued")
            elif line == "DATA": data = True; self.say("354 end with a dot on its own line")
            elif line.startswith("RCPT TO:<nobody@"): self.say("550 5.1.1 no such user")
            elif line == "QUIT": self.say("221 bye"); return
            else: self.say("250 OK")
socketserver.TCPServer.allow_reuse_address = True
socketserver.TCPServer(("127.0.0.1", 2525), Mail).serve_forever()
PY
python3 fake_smtp.py &>/dev/null &
sleep 1
printf 'From: Shop <shop@example.test>\r\nTo: asha@example.test\r\nSubject: Your order\r\n\r\nThank you!\r\n' > mail.txt
curl -sv smtp://127.0.0.1:2525 --mail-from shop@example.test --mail-rcpt asha@example.test \
  --upload-file mail.txt 2>&1 | grep -E '^[<>] ' | tr -d '\r'
```

```text
< 220 mail.example.test ready
> EHLO mail.txt
< 250 OK
> MAIL FROM:<shop@example.test>
< 250 OK
> RCPT TO:<asha@example.test>
< 250 OK
> DATA
< 354 end with a dot on its own line
< 250 OK, queued
```

| Command | Meaning |
|---|---|
| `EHLO` | Hello, what can you do? (Extended SMTP; the old form is `HELO`) |
| `MAIL FROM` | Sender on the **envelope** |
| `RCPT TO` | Receiver on the envelope |
| `DATA` | Now comes the mail: headers, empty line, text |

Important: the **envelope sender** and the **`From:` header** are two different things. SMTP itself checks neither. That is why faking a sender is so easy, and why SPF, DKIM and DMARC exist.

Answers:

```bash
curl -sS smtp://127.0.0.1:2525 --mail-from shop@example.test --mail-rcpt nobody@example.test \
  --upload-file mail.txt 2>&1 || true
```

```text
curl: (55) RCPT failed: 550
```

| Code | Meaning | What to do |
|---|---|---|
| 2xx | Accepted | (Accepted does not mean "in the inbox") |
| **4xx** | Not now: greylisting, too many | Try again later. Mail servers do this by themselves |
| **5xx** | Never: no such user, blocked | Don't send to this address again |

A mail that comes back is a **bounce**. Many bounces and spam complaints ruin the **reputation** of your domain.

## The DNS records

| Record | Name | Says |
|---|---|---|
| **MX** | `example.com` | Which server **receives** mail for us |
| **SPF** (TXT) | `example.com` | Which servers may **send** for us |
| **DKIM** (TXT or CNAME) | `selector._domainkey.example.com` | Public key to check the **signature** of each mail |
| **DMARC** (TXT) | `_dmarc.example.com` | What to do if the checks fail, and where to send reports |
| **PTR** | The sending IP | Name of the server. Only for your own mail servers |

Look at real ones:

```bash
dig +short MX gmail.com | sort -n | head -2
dig +short TXT gmail.com | grep spf
dig +short TXT _dmarc.gmail.com
```

```text
5 gmail-smtp-in.l.google.com.
10 alt1.gmail-smtp-in.l.google.com.
"v=spf1 redirect=_spf.google.com"
"v=DMARC1; p=none; sp=quarantine; rua=mailto:mailauth-reports@google.com"
```

### SPF

```text
v=spf1 include:amazonses.com include:_spf.google.com ~all
```

- Only **one** SPF record per domain. Two records make both invalid. Join them into one.
- At most **10** DNS lookups in it.
- `-all` = reject others, `~all` = mark as suspicious.
- SPF checks the **envelope** sender, and it breaks when a mail is forwarded.

### DKIM

The sending service signs the mail with a private key; the public key is in DNS. The signature stays valid after forwarding if nobody changes the mail. The **selector** lets you have several keys, one per service.

### DMARC

DMARC connects this with the address that people see. It passes if SPF **or** DKIM passes **and** the domain fits the `From:` header (**alignment**).

```text
v=DMARC1; p=none; rua=mailto:dmarc@example.com
```

| Policy | Effect |
|---|---|
| `p=none` | Only send me reports. **Start here** |
| `p=quarantine` | Put failing mail into spam |
| `p=reject` | Refuse it |

Go step by step: `none`, read the reports for some weeks, fix forgotten senders (newsletter tool, invoices), then `quarantine`, then `reject`.

**Gmail's rules:** every sender needs SPF or DKIM. Who sends more than 5,000 mails a day to Gmail needs SPF, DKIM **and** DMARC, plus one-click unsubscribe for marketing mail. The spam rate must stay below 0.3%.

A domain that never sends mail should say so: `v=spf1 -all` and `v=DMARC1; p=reject`.

## Sending from your app

Don't run your own mail server for this. Use a service: Amazon SES, Resend, Postmark, SendGrid, Mailgun.

- EC2 blocks outgoing port **25** by default. Use **587** or the HTTPS API of the service.
- New SES accounts are in a **sandbox**: only to addresses you verified.
- Send in the **background** (queue), not in the request. A slow mail service must not make the checkout slow.
- Use a subdomain such as `mail.example.com` for newsletters, so that their reputation does not hurt your important mail.
- For tests use a catcher such as Mailpit: it shows mails, but sends nothing.

## Mail does not arrive: checklist

1. Did the service accept it? Look in its log for the message id.
2. Bounce or complaint? Is the address on the suppression list?
3. `dig` SPF, DKIM and DMARC. In Gmail, "Show original" says PASS or FAIL for each.
4. In spam? Check the text, links and the domain's reputation.
5. Connection timeout? Port 25 is blocked: use 587.

## Common mistakes

- Two SPF records after adding a second service.
- `p=reject` on the first day. Your own invoices disappear.
- A contact form that puts the visitor's address into `From:`. DMARC fails. Use your own address and set `Reply-To`.
- Mail password in Git. Bots find it and send spam in your name.

---
← [FTP, FTPS and SFTP](06-ftp-vs-sftp.md) | [Section overview](README.md) · [Quick view](notes.md) | [SSH and port forwarding](08-ssh-and-port-forwarding.md) →
