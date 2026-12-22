# HTTP

> Part of **Networking** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**HTTP** is the language between clients and web servers: the client sends a **request**, the server sends a **response**. It is **stateless**: each request stands alone. Cookies or tokens give it a memory.

## A small server to play with

nginx runs here as a normal user with its own config:

```bash
mkdir -p site logs && echo '<h1>Shop</h1>' > site/index.html
cat > nginx.conf <<'CONF'
pid logs/nginx.pid;
error_log logs/error.log;
events {}
http {
  access_log logs/access.log;
  client_body_temp_path logs/b; proxy_temp_path logs/p; fastcgi_temp_path logs/f;
  uwsgi_temp_path logs/u; scgi_temp_path logs/s;
  server {
    listen 8080;
    root site;
    location /old     { return 301 /; }
    location /admin   { return 403; }
    location /api     { proxy_pass http://127.0.0.1:9999; }   # nothing runs there
  }
}
CONF
/usr/sbin/nginx -e logs/error.log -p "$PWD" -c nginx.conf
curl -s http://localhost:8080/
```

```text
<h1>Shop</h1>
```

## Request and response

```bash
curl -sv http://localhost:8080/ 2>&1 | grep -E '^[<>]' | tr -d '\r'
```

```text
> GET / HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Tue, 22 Dec 2026 16:09:36 GMT
< Content-Type: text/html
< Content-Length: 14
< Last-Modified: Tue, 22 Dec 2026 16:09:36 GMT
< Connection: keep-alive
< ETag: "6b2aa0c0-e"
< Accept-Ranges: bytes
< 
<h1>Shop</h1>
```

- `>` is the request: **method**, path, version, then headers.
- `<` is the response: **status code**, then headers. The body comes after an empty line.
- The `Host` header lets one server with one IP address serve many sites.

## Methods

| Method | Use | Safe (only reads) | Idempotent |
|---|---|---|---|
| **GET** | Read | Yes | Yes |
| **HEAD** | Like GET, headers only | Yes | Yes |
| **POST** | Create, or start an action | No | **No** |
| **PUT** | Replace completely | No | Yes |
| **PATCH** | Change a part | No | Not always |
| **DELETE** | Delete | No | Yes |
| **OPTIONS** | What is allowed? (CORS preflight) | Yes | Yes |

**Idempotent**: doing it twice has the same effect as once. Proxies and clients may repeat such requests after an error. A repeated POST can create two orders, so payment APIs use an **idempotency key**.

## Status codes

| Group | Meaning |
|---|---|
| 1xx | Information (101 = change to WebSocket) |
| 2xx | Worked |
| 3xx | Look somewhere else |
| 4xx | The **client** made a mistake |
| 5xx | The **server** has a problem |

```bash
for p in / /old /admin /missing /api; do
  printf '%-9s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code} %{redirect_url}' http://localhost:8080$p)"
done
tail -1 logs/error.log | grep -o 'connect() failed.*refused)'
```

```text
/         200 
/old      301 http://localhost:8080/
/admin    403 
/missing  404 
/api      502 
connect() failed (111: Connection refused)
```

The ones you need:

| Code | Meaning | First thought |
|---|---|---|
| 200 / 201 / 204 | OK / created / OK without body | |
| 301 / 308 | Moved forever | Browsers cache it. 308 keeps the method |
| 302 / 307 | Moved for now | 307 keeps the method |
| 304 | Not changed, use your copy | Caching works |
| 400 | Bad request | Wrong JSON, header too big |
| 401 / 403 | Who are you? / I know you, but no | Token / permission, WAF, file rights |
| 404 / 405 | Not found / wrong method | Route or proxy path |
| 409 / 422 | Conflict / data not valid | |
| 413 | Body too large | `client_max_body_size` in nginx |
| 429 | Too many requests | Rate limit; read `Retry-After` |
| 500 | App crashed on this request | **App log** |
| **502** | The proxy got a bad answer or none | App is down or wrong port |
| **503** | Not available | No healthy target, overload, maintenance |
| **504** | The proxy waited too long | App or database is slow |

For 502 and 504, the message comes from the **proxy**. Read the proxy's error log first, as above, then the app.

## Headers

| Header | Direction | Meaning |
|---|---|---|
| `Host` | Request | Which site |
| `Content-Type` | Both | Format, `application/json` |
| `Authorization` | Request | `Bearer <token>` |
| `Accept-Encoding` / `Content-Encoding` | Request / response | Compression: gzip, br |
| `Cache-Control` | Both | `max-age=31536000, immutable`, `no-store` |
| `ETag` / `If-None-Match` | Response / request | Version of a file |
| `Set-Cookie` / `Cookie` | Response / request | Use `HttpOnly; Secure; SameSite=Lax` |
| `X-Forwarded-For`, `X-Forwarded-Proto` | Added by a proxy | Real client IP and `https`. Trust them only from your own proxy |
| `Strict-Transport-Security` | Response | "Use only HTTPS for me" (HSTS) |

### Caching with an ETag

```bash
TAG=$(curl -sI http://localhost:8080/ | tr -d '\r' | awk '/^ETag/ {print $2}')
curl -s -o /dev/null -w 'first:  %{http_code}, %{size_download} bytes\n' http://localhost:8080/
curl -s -o /dev/null -w 'second: %{http_code}, %{size_download} bytes\n' -H "If-None-Match: $TAG" http://localhost:8080/
```

```text
first:  200, 14 bytes
second: 304, 0 bytes
```

Rule for web apps: files with a hash in the name (`app.3f9a.js`) can be cached for a year; `index.html` should be checked every time (`no-cache`). `no-cache` means "ask first"; `no-store` means "never keep".

### Cookies and CORS

A **cookie** is a small text that the server sets and the browser sends back. **CORS** is a rule of the **browser**: JavaScript from `a.com` may read answers from `b.com` only if `b.com` allows it with `Access-Control-Allow-Origin`. That is why `curl` works and the browser does not.

## Versions

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | **QUIC over UDP** |
| Format | Text | Binary | Binary |
| Several requests on one connection | One after another | At the same time (**multiplexing**) | At the same time |
| One lost packet | Blocks this connection | Blocks **all** streams | Blocks only its own stream |
| Encryption | Optional | In browsers always | Always |
| Firewall | TCP 443 | TCP 443 | **UDP 443** |

You normally turn on HTTP/2 and HTTP/3 at the **CDN or load balancer**; behind it HTTP/1.1 is fine. A server tells the browser about HTTP/3 with the header `alt-svc: h3=":443"`. The meaning of methods, codes and headers is the same in all versions. Old advice such as joining all files into one, or spreading files over many host names, was for HTTP/1.1.

**WebSocket** starts as an HTTP/1.1 request and gets the answer `101`. Behind nginx you must pass the `Upgrade` and `Connection` headers.

## Where is the time lost?

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  first byte %{time_starttransfer}  total %{time_total}\n' https://example.com
```

```text
dns 0.060120  tcp 0.094911  tls 0.167249  first byte 0.225359  total 0.227837
```

The times are added up from the start. A big step between `tls` and `first byte` = the server thinks for a long time. A big step to `total` = large body or slow line.

## Stop the test server

```bash
kill "$(cat logs/nginx.pid)"
```

## Common mistakes

- Answering 200 with `{"error": …}` in the body. Monitoring and load balancers think all is fine.
- A 301 for a test. Browsers remember it; use 302 first.
- Tokens in the URL. They end up in logs and browser history.
- A health check on `/` that redirects or needs a login. Make a small `/health`.

---
← [DNS](03-dns.md) | [Section overview](README.md) · [Quick view](notes.md) | [HTTPS and the TLS handshake](05-https-and-tls.md) →
