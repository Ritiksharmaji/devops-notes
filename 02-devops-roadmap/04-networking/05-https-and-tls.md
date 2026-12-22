# HTTPS and the TLS handshake

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## HTTP and HTTPS

**HTTPS** is HTTP inside a **TLS** connection. "SSL" is the old name; all SSL versions are broken and gone, but people still say "SSL certificate".

| | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Others on the way can read and change it | **Yes** | No |
| You know who the server is | No | Yes, by the certificate |
| HTTP/2 and modern browser features | No | Yes |

TLS gives three things: **encryption** (nobody can read), **integrity** (nobody can change), **authentication** (it is the right server). It does **not** say that a site is honest: a fake shop can have a valid certificate.

| Version | State |
|---|---|
| SSL 2, SSL 3, TLS 1.0, TLS 1.1 | Outdated. Turn off |
| **TLS 1.2** | Fine, with modern ciphers |
| **TLS 1.3** | Best: faster and simpler |

## The parts

- **Private key**: secret, stays on the server.
- **Public key**: in the certificate, for everyone.
- **Certificate**: "this public key belongs to `shop.example.com`", signed by a CA, with an end date.
- **CA** (certificate authority): signs certificates. Browsers and systems have a list of CAs they trust.
- **Chain**: your certificate ← intermediate ← root. The server must send its own certificate **and the intermediate**.

## The TLS 1.3 handshake

```text
client                                              server
  |-- ClientHello: versions, ciphers, key share,  -->|
  |                server name (SNI), ALPN           |
  |<- ServerHello: chosen cipher, key share ---------|   from here all is encrypted
  |<- certificate, proof with private key, Finished -|
  |   (client checks the certificate)                |
  |-- Finished + first HTTP request ---------------->|
```

- **Key exchange** (ECDHE): both sides send a public part and calculate the same secret. The secret itself is never sent. New keys for each connection give **forward secrecy**: a key stolen later can't open old recordings.
- The slow public key method is used only at the start. The data then uses fast symmetric encryption (AES-GCM or ChaCha20).
- **SNI**: the client says which host name it wants, so one IP can have many certificates.
- **ALPN**: they agree on HTTP/2 or HTTP/1.1.

| | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Round trips before data | 2 | **1** |
| RSA key exchange (no forward secrecy) | Possible | Removed |
| Certificate visible on the wire | Yes | Encrypted |

A **cipher suite** names the methods, for example `TLS_AES_256_GCM_SHA384`.

## Make a test certificate

First your own small CA, then a certificate signed by it. This is for **learning and internal tests only**.

```bash
# 1. the CA: key + certificate that signs itself
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 30 \
  -keyout ca.key -out ca.crt -subj "/CN=Notes Test CA" 2>/dev/null

# 2. the server: key + request (CSR)
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout server.key -out server.csr -subj "/CN=shop.test" 2>/dev/null

# 3. the CA signs the request and adds the names
printf 'subjectAltName=DNS:shop.test,DNS:www.shop.test\nextendedKeyUsage=serverAuth\n' > ext.cnf
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 10 -extfile ext.cnf -out server.crt 2>&1
chmod 600 ca.key server.key
```

```text
Certificate request self-signature ok
subject=CN = shop.test
```

Browsers look only at the **subjectAltName** (SAN), not at the CN.

## Inspect it

```bash
openssl x509 -in server.crt -noout -subject -issuer -ext subjectAltName
openssl verify -CAfile ca.crt server.crt
openssl x509 -in server.crt -noout -checkend $((20*24*3600)) || true   # still valid in 20 days?
```

```text
subject=CN = shop.test
issuer=CN = Notes Test CA
X509v3 Subject Alternative Name: 
    DNS:shop.test, DNS:www.shop.test
server.crt: OK
Certificate will expire
```

Do key and certificate belong together? Compare their public keys:

```bash
a=$(openssl x509 -in server.crt -noout -pubkey | sha256sum)
b=$(openssl pkey -in server.key -pubout | sha256sum)
if [ "$a" = "$b" ]; then echo "they match"; else echo "WRONG KEY"; fi
```

```text
they match
```

## Use it in nginx

```bash
mkdir -p site logs && echo 'hello over TLS' > site/index.html
cat > nginx.conf <<'CONF'
pid logs/nginx.pid;
events {}
http {
  access_log off;
  client_body_temp_path logs/b; proxy_temp_path logs/p; fastcgi_temp_path logs/f;
  uwsgi_temp_path logs/u; scgi_temp_path logs/s;
  server {                                   # port 80 only sends to HTTPS
    listen 8080;
    return 301 https://$host:8443$request_uri;
  }
  server {
    listen 8443 ssl http2;                   # since nginx 1.25.1: "http2 on;" on its own line
    server_name shop.test;
    ssl_certificate     server.crt;          # real life: fullchain.pem
    ssl_certificate_key server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    root site;
  }
}
CONF
/usr/sbin/nginx -e logs/error.log -p "$PWD" -c nginx.conf
R="--resolve shop.test:8443:127.0.0.1"
curl -s $R https://shop.test:8443/ -S 2>&1 | head -1 || true
echo ---
curl -s $R --cacert ca.crt https://shop.test:8443/ -w 'HTTP/%{http_version}\n'
```

```text
curl: (60) SSL certificate problem: unable to get local issuer certificate
---
hello over TLS
HTTP/2
```

The first call fails because the system does not know our CA. The second one gets the CA file and works. (`-k` would switch off the check. Never do that in scripts.)

Now look at the handshake:

```bash
openssl s_client -connect 127.0.0.1:8443 -servername shop.test -CAfile ca.crt -brief </dev/null 2>&1 \
  | grep -E 'Protocol|Ciphersuite|Peer cert|Verification'
echo --- wrong name
curl -sS --resolve other.test:8443:127.0.0.1 --cacert ca.crt https://other.test:8443/ 2>&1 | head -1 || true
echo --- old version
curl -sS $R --cacert ca.crt --tls-max 1.1 https://shop.test:8443/ 2>&1 | head -1 || true
kill "$(cat logs/nginx.pid)"
```

```text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN = shop.test
Verification: OK
--- wrong name
curl: (60) SSL: no alternative certificate subject name matches target host name 'other.test'
--- old version
curl: (35) OpenSSL/3.0.13: error:0A0000BF:SSL routines::no protocols available
```

The last error comes from the client: today's OpenSSL on Ubuntu does not even offer TLS 1.1.

## Check a real site

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -issuer -enddate
```

```text
issuer=C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
notAfter=Feb 22 23:53:08 2027 GMT

```

## Certificates in real life

| Way | When |
|---|---|
| **Let's Encrypt** with certbot, Caddy, Traefik, cert-manager | Your own servers and Kubernetes. Free, automatic |
| **AWS ACM** | On load balancers and CloudFront. Renews by itself |
| Platform (Vercel, Netlify, Cloudflare) | Done for you |
| Own CA | Internal services, mTLS |

Let's Encrypt must see that the domain is yours (**ACME challenge**):

| Challenge | How | Note |
|---|---|---|
| **HTTP-01** | A file on port **80** | Port 80 must be open |
| **DNS-01** | A TXT record `_acme-challenge` | Needed for wildcards `*.example.com` |

```bash
# no-run  (needs a real domain)
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run
```

**Lifetimes get shorter.** Public certificates may be valid for at most 200 days since 15 March 2026, 100 days from 15 March 2027 and **47 days** from 15 March 2029. Let's Encrypt (90 days) plans 45 days by 2028. So renewing by hand has no future: automate it and set an alarm for 14 days before the end.

**mTLS**: the client shows a certificate too. Used between services (service mesh) and for some APIs.

## Errors and what they mean

| Error | Cause |
|---|---|
| `certificate has expired` | Renewal failed, or the server did not reload. Also check the clock |
| `unable to get local issuer certificate` | The intermediate is missing: use `fullchain.pem`. Or a private CA |
| `no alternative certificate subject name matches` | Name is not in the SAN |
| `self-signed certificate` | Test certificate in use |
| `wrong version number` | You speak HTTPS to an HTTP port |
| `handshake failure` | No common version or cipher |
| Redirect loop | The proxy ends TLS, the app sees HTTP and redirects again. Use `X-Forwarded-Proto` |

"Works in the browser but not in curl or Java" is nearly always the missing intermediate.

## Common mistakes

- A private key in Git. Then it is no longer private: get a new certificate and revoke the old one.
- `curl -k`, `NODE_TLS_REJECT_UNAUTHORIZED=0` or a trust-all manager in Java "just for now".
- Closing port 80 completely. Users who type the name without `https` get nothing, and HTTP-01 fails.
- Renewing the file, but not reloading the web server.

---
← [HTTP](04-http.md) | [Section overview](README.md) · [Quick view](notes.md) | [FTP, FTPS and SFTP](06-ftp-vs-sftp.md) →
