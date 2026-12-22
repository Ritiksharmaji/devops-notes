# How to build a web server image

> Part of **Dockerfile and Images** (GeeksforGeeks Docker tutorial, section 3). Notes are in my own words.

## Three common cases

| You have | Image | Example here |
|---|---|---|
| Plain HTML, CSS, JS | nginx + your files | Part 1 |
| React, Vue, Angular | Build with Node, serve with nginx | Part 2 |
| A Node (or Java, Python) server | The runtime + your app | Part 3 |

Older tutorials start from `ubuntu`, install Apache or nginx with `apt-get`, and copy a page. It works, but the image is bigger and you must maintain the setup. The official `nginx` image already does this well.

## Part 1: a static site with nginx

```html
<!-- file: site/index.html -->
<!doctype html>
<title>My site</title>
<h1>Hello from nginx</h1>
```

```nginx
# file: nginx.conf
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;

    # files with a hash in the name never change: cache them for a year
    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
        try_files $uri =404;
    }

    # unknown paths go to index.html, so client-side routes work
    location / {
        add_header Cache-Control "no-cache";
        try_files $uri $uri/ /index.html;
    }

    location = /health {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }
}
```

```dockerfile
# file: Dockerfile
FROM nginx:1.29-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
EXPOSE 80
HEALTHCHECK --interval=10s --timeout=3s --start-interval=1s --start-period=10s \
  CMD wget -qO- http://127.0.0.1/health || exit 1
```

There is no `CMD`, because the base image already has one: `nginx -g "daemon off;"`. **`daemon off` keeps nginx in the foreground.** A container lives only as long as its main process, so a server that moves to the background would stop the container at once.

```bash
docker build -q -t df-site . > /dev/null
docker run --rm df-site nginx -t 2>&1 | tail -2
docker run -d --name df-site-c -p 8061:80 df-site > /dev/null
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8061/
curl -s http://localhost:8061/health
curl -s -o /dev/null -w 'deep link: %{http_code}\n' http://localhost:8061/orders/42
curl -s -o /dev/null -w 'missing asset: %{http_code}\n' http://localhost:8061/assets/none.js
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
<!doctype html>
<title>My site</title>
<h1>Hello from nginx</h1>
ok
deep link: 200
missing asset: 404
```

- `nginx -t` tests the config. Do this before you run a new config.
- `/orders/42` is not a file, but it returns the page. A React router can then show the right screen.
- A missing file in `/assets/` gives a real 404, not a confusing HTML page.

Look at the health and the logs:

```bash
until [ "$(docker inspect -f '{{.State.Health.Status}}' df-site-c)" = healthy ]; do sleep 1; done
docker ps --filter name=df-site-c --format '{{.Names}}: {{.Status}}'
docker logs df-site-c 2>&1 | grep 'orders' | cut -d'"' -f2,3
```

```text
df-site-c: Up 1 second (healthy)
GET /orders/42 HTTP/1.1" 200 65
```

The official image links the nginx log files to **stdout and stderr**, so `docker logs` works. Your own apps should also log to stdout, not to files.

## Part 2: build a front end, then serve it

Browsers need only the built files, not Node. So use two stages. Here a tiny script stands for `vite build`:

```js
// file: web/build.js
import { mkdirSync, writeFileSync } from "node:fs";
mkdirSync("dist/assets", { recursive: true });
writeFileSync("dist/assets/app.4f2a.js", `document.title = "Built app";`);
writeFileSync("dist/index.html", `<h1>API: ${process.env.VITE_API_URL}</h1><script src="/assets/app.4f2a.js"></script>`);
```

```dockerfile
# file: web.Dockerfile
FROM node:22-alpine AS build
WORKDIR /app
# in a real project: COPY package*.json ./ and RUN npm ci
ARG VITE_API_URL=/api
ENV VITE_API_URL=$VITE_API_URL
COPY web/build.js ./build.mjs
RUN node build.mjs

FROM nginx:1.29-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

```bash
docker build -q -f web.Dockerfile --build-arg VITE_API_URL=https://api.example.com -t df-web . > /dev/null
docker run -d --name df-web-c -p 8062:80 df-web > /dev/null
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8062/; echo
curl -sI http://localhost:8062/assets/app.4f2a.js | grep -i cache-control
docker run --rm df-web sh -c 'command -v node || echo "no node in the final image"'
```

```text
<h1>API: https://api.example.com</h1><script src="/assets/app.4f2a.js"></script>
Cache-Control: public, max-age=31536000, immutable
no node in the final image
```

**Trap:** front-end variables such as `VITE_API_URL` are written into the JavaScript at **build** time. Setting them with `docker run -e` later does nothing. Use a relative URL like `/api` (nginx forwards it), or load a small config file at start. And never put a secret there, because every visitor can read it.

## Part 3: a Node web server

```js
// file: api/server.js
const http = require("node:http");
const port = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.setHeader("Content-Type", "application/json");
  if (req.url === "/health") return res.end('{"status":"ok"}');
  res.end(JSON.stringify({ message: "Hello from Node", path: req.url }));
});

// 0.0.0.0 = listen on all network interfaces, not only inside the container
server.listen(port, "0.0.0.0", () => console.log(`listening on ${port}`));

process.on("SIGTERM", () => {
  console.log("closing");
  server.close(() => process.exit(0));
});
```

```dockerfile
# file: api/Dockerfile
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
# with dependencies, add here:
#   COPY package.json package-lock.json ./
#   RUN npm ci --omit=dev
COPY server.js .
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --start-interval=1s --start-period=10s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "server.js"]
```

```bash
docker build -q -t df-api ./api > /dev/null
docker run -d --name df-api-c -p 8063:3000 df-api > /dev/null
curl -s --retry 10 --retry-delay 1 --retry-connrefused --retry-all-errors http://localhost:8063/users; echo
docker stop df-api-c > /dev/null
docker logs df-api-c
docker inspect -f 'exit code {{.State.ExitCode}}' df-api-c
```

```text
{"message":"Hello from Node","path":"/users"}
listening on 3000
closing
exit code 0
```

Here the build context is `./api`, so `COPY server.js .` looks inside that folder. The version with Express, dependencies and a build step is in [How to optimize an image](04-optimize-an-image.md).

## Checklist for a web server image

- [ ] The process stays in the **foreground**
- [ ] It listens on `0.0.0.0`, not `127.0.0.1`
- [ ] `CMD` uses the exec form, and the app handles `SIGTERM`
- [ ] It logs to stdout
- [ ] It runs as a non-root user
- [ ] It has a cheap `/health` path
- [ ] Settings come from environment variables, with no secrets in the image

The official nginx image starts its master process as root (it opens port 80) and the workers run as the user `nginx`. If your platform forbids root, use `nginxinc/nginx-unprivileged`, which listens on 8080.

## Common mistakes

| You see | Likely reason |
|---|---|
| Container exits at once | The server went to the background, or it crashed. Read `docker logs` |
| `connection refused` or `empty reply` | The app listens on `localhost` only, or the wrong port is in `-p` |
| Old page after a change | You did not rebuild the image, or the browser cached it |
| nginx default page | Files were copied to the wrong folder. It must be `/usr/share/nginx/html` |
| 404 when refreshing a React route | `try_files ... /index.html` is missing |
| `port is already allocated` | Another container uses this host port. Change the left number in `-p` |

## Clean up

```bash
docker rm -f df-site-c df-web-c df-api-c
docker image rm df-site df-web df-api
```

---
← [How to optimize an image](04-optimize-an-image.md) | [Section overview](README.md) · [Quick view](notes.md)
