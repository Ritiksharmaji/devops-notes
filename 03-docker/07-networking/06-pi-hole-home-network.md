# Pi-hole home network with Docker

> Part of **Docker networking** (GeeksforGeeks Docker tutorial, section 7). Notes are in my own words.

## What Pi-hole does

Before a device opens any site, it asks a **DNS server** "what is the IP of this name?". **Pi-hole** is a DNS server for your home. If the name is on a blocklist (ads, trackers), it gives a useless answer such as `0.0.0.0`, and the ad never loads. Other names go to a normal **upstream** DNS server.

```text
phone / TV / laptop --DNS query--> Pi-hole --+-- on blocklist?  -> 0.0.0.0  (blocked)
                                             +-- otherwise      -> upstream DNS -> real IP
```

It works for every device, even TVs with no ad blocker. It is also a good networking exercise: UDP ports, a port clash with the host, volumes and capabilities.

Limits, to be honest about "secure":

- It blocks by **name**. Ads from the same domain as the content (YouTube, for example) still show.
- It does not encrypt traffic and is not a VPN or an antivirus.
- An app that uses its own encrypted DNS can go around it.

## What you need

- A machine that is **always on**: a Raspberry Pi, a mini PC, a small Linux server. If it is off, the home has no DNS.
- A **fixed LAN IP** for it (make a DHCP reservation in the router). Below it is `192.168.1.50`.
- Linux is the best choice. Docker Desktop on a laptop is fine only for a try.

## Step 1: free port 53 (Ubuntu, Fedora)

`systemd-resolved` already listens on port 53 there, so Docker can't bind it. Don't disable the whole service, as older guides do; turn off only its **stub listener**. These are the steps from the Pi-hole docs:

```bash
# no-run  (Linux host with systemd-resolved)
sudo ss -lntup | grep ':53 '      # who uses port 53?
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' | sudo tee /etc/systemd/resolved.conf.d/no-stub.conf
sudo rm -f /etc/resolv.conf
sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

## Step 2: the Compose file (Pi-hole v6)

Pi-hole **v6** changed its settings. Every setting is now `FTLCONF_<section>_<name>`. Old guides use `WEBPASSWORD` and `pihole -a -p`; those are from v5.

```yaml
# file: compose.yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:2026.12.0        # pin a release; read the notes before you move up
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8080:80/tcp"                     # admin page (host 8080, so 80 stays free)
      - "8443:443/tcp"                    # admin page, self-signed certificate
      # - "67:67/udp"                     # only if Pi-hole is also your DHCP server
    environment:
      TZ: "Asia/Kolkata"
      FTLCONF_dns_upstreams: "1.1.1.1;9.9.9.9"
      FTLCONF_dns_listeningMode: "ALL"    # needed on a bridge network
      WEBPASSWORD_FILE: pihole_webpasswd  # name of the secret below
    volumes:
      - ./etc-pihole:/etc/pihole          # settings, lists and history
    secrets:
      - pihole_webpasswd
    # cap_add:
    #   - NET_ADMIN                       # only if Pi-hole is your DHCP server
    restart: unless-stopped

secrets:
  pihole_webpasswd:
    file: ./pihole_password.txt
```

Why each part is there:

| Part | Reason |
|---|---|
| `53/tcp` and `53/udp` | DNS uses UDP mostly, TCP for large answers. You need both |
| `FTLCONF_dns_upstreams` | Where normal names go. Separate with `;` |
| `FTLCONF_dns_listeningMode: ALL` | On a bridge network, queries come from another subnet, and Pi-hole would refuse them |
| `./etc-pihole` | Without it, every image update deletes your settings |
| `WEBPASSWORD_FILE` + secret | Keeps the password out of the Compose file and Git |
| No `NET_ADMIN` | The docs say it is safe to skip if you don't use DHCP or IPv6 router advertisements. Less power is better |

A setting given as an environment variable is **read-only** in the web page. To change it, edit the file and run `docker compose up -d`.

Check the file before you start it. This needs no image:

```bash
echo "change-me-please" > pihole_password.txt
docker compose config --quiet && echo "compose file is valid"
docker compose config --format json | grep -c '"target": 53'
```

```text
compose file is valid
2
```

Two mappings for port 53: TCP and UDP. Add `pihole_password.txt` and `etc-pihole/` to `.gitignore`.

## Step 3: start and test

```bash
# no-run  (downloads the image and needs port 53)
docker compose up -d
docker compose logs -f pihole
```

Test from another device **before** you change the router:

```bash
# no-run  (192.168.1.50 = your Pi-hole machine)
nslookup example.com 192.168.1.50        # a normal answer
nslookup doubleclick.net 192.168.1.50    # expected 0.0.0.0 if it is on your list
```

Admin page: `http://192.168.1.50:8080/admin/`.

## Step 4: use it for the whole home

| Where | What to set | Effect |
|---|---|---|
| **Router** (best) | DHCP → DNS server = `192.168.1.50` | Every device, after it reconnects |
| One device | Wi-Fi settings → DNS → manual | Only that device, good for a first try |

Don't add a public DNS as the "secondary". Devices may use either one at any time, so ads come back at random. For safety, run a second Pi-hole.

If the router gives out an IPv6 DNS address, devices can go around Pi-hole through it. Change or switch off that one too.

## Step 5: look after it

```bash
# no-run  (daily use)
docker exec pihole pihole status
docker exec pihole pihole -g          # update the blocklists now (also runs weekly)
docker exec pihole pihole disable 5m  # pause blocking for 5 minutes
```

To update: read the release notes, change the tag, then `docker compose pull && docker compose up -d`. The Pi-hole team advises **against** automatic updates, as a bad night update cuts DNS for the whole home.

## Safety

- **Never open port 53 to the internet.** An open DNS server gets used for attacks on others. `listeningMode: ALL` answers anyone who can reach it, so the router must not forward 53. On a cloud server, remember that Docker's published ports [bypass ufw](02-docker-ports.md).
- Set a strong admin password. Pi-hole shows which sites each person at home looks up, so treat the logs as private data.

## Common mistakes

- `address already in use` on 53: Step 1 was skipped.
- Forgetting the `/udp` line. Then almost nothing resolves.
- Setting the container's own `dns:` to `127.0.0.1`. The docs advise against it.
- Making Pi-hole the **host's** only DNS too. If Pi-hole is down, the host can't resolve names to pull its image again.
- Pointing the router at Pi-hole without a fixed IP. After a reboot the address may change, and the internet "stops".

---

← [Default bridge networking](05-default-bridge-networking.md) | [Section overview](README.md) · [Quick view](notes.md)
