# Remote debugging a Java app in Kubernetes

> Part of **Projects and practice** (GeeksforGeeks Kubernetes tutorial, section 9). Notes are in my own words.

Sometimes a bug appears only in the cluster: other data, other settings, other network. With **remote debugging**, the IDE on your laptop connects to the JVM in the Pod. You set breakpoints and look at variables as if it ran locally.

```text
 IntelliJ / VS Code / jdb                         Pod
 localhost:5005  --> kubectl port-forward --> 127.0.0.1:5005  JVM with the JDWP agent
                     (encrypted, uses your
                      cluster login)
```

**JDWP** (Java Debug Wire Protocol) is built into the JVM. Port 5005 is only a habit.

## The one option you need

```text
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005
```

| Part | Meaning |
|---|---|
| `server=y` | The JVM waits for the debugger to connect |
| `suspend=n` | Start normally. `y` = wait at the start until a debugger comes (for startup bugs) |
| `address=127.0.0.1:5005` | Listen **only inside the Pod** |

**Why not `address=*:5005`, as in most guides?** JDWP has **no password**. Who reaches the port can run any code in your app. `port-forward` connects to `localhost` inside the Pod, so `127.0.0.1` is enough, and no other Pod can connect.

Old guides show `-Xdebug -Xrunjdwp:…`. That is the form from before Java 5. Use `-agentlib`.

## The app

A small price service. It has a rule to look at: 10 % discount for more than 10 pieces.

```java
// file: App.java
import com.sun.net.httpserver.HttpServer;
import java.net.InetSocketAddress;

public class App {
    static int price(int quantity) {
        int unit = 40;
        int total = unit * quantity;
        if (quantity > 10) {
            total = total - total / 10;
        }
        return total;
    }

    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/price", exchange -> {
            int quantity = Integer.parseInt(exchange.getRequestURI().getQuery().split("=")[1]);
            byte[] body = ("total " + price(quantity) + "\n").getBytes();
            exchange.sendResponseHeaders(200, body.length);
            exchange.getResponseBody().write(body);
            exchange.close();
        });
        server.createContext("/healthz", exchange -> {
            exchange.sendResponseHeaders(204, -1);
            exchange.close();
        });
        server.start();
        System.out.println("listening on 8080");
    }
}
```

An init container compiles it, so that no image build is needed. `javac -g` keeps the names of local variables; Maven and Gradle do this by default.

```yaml
# file: app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: price
spec:
  replicas: 1
  selector:
    matchLabels: { app: price }
  template:
    metadata:
      labels: { app: price }
    spec:
      initContainers:
        - name: compile
          image: eclipse-temurin:21-jdk-alpine
          command: ["javac", "-g", "-d", "/out", "/src/App.java"]
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 512Mi }
          volumeMounts:
            - { name: src, mountPath: /src }
            - { name: out, mountPath: /out }
      containers:
        - name: app
          image: eclipse-temurin:21-jdk-alpine
          command: ["java", "-cp", "/out", "App"]
          ports:
            - { name: http, containerPort: 8080 }
          readinessProbe:
            httpGet: { path: /healthz, port: http }
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            initialDelaySeconds: 10
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 384Mi }
          volumeMounts:
            - { name: out, mountPath: /out }
      volumes:
        - name: src
          configMap: { name: price-src }
        - name: out
          emptyDir: {}
```

```bash
kubectl create namespace jdbg
kubectl create configmap price-src -n jdbg --from-file=App.java
kubectl apply -n jdbg -f app.yaml
kubectl rollout status -n jdbg deployment/price --timeout=300s
kubectl logs -n jdbg deployment/price
```

## Step 1: switch debugging on

No new image is needed. The JVM reads the variable **`JAVA_TOOL_OPTIONS`** at the start. We keep the debug settings in a separate patch file, so that they never get into the normal YAML:

```yaml
# file: debug-patch.yaml
spec:
  template:
    spec:
      containers:
        - name: app
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005"
          livenessProbe: null
```

```bash
kubectl patch deployment price -n jdbg --patch-file debug-patch.yaml
kubectl rollout status -n jdbg deployment/price --timeout=300s
kubectl logs -n jdbg deployment/price
```

The log now also says that the JVM listens for `dt_socket` on 5005.

**Why remove the liveness probe?** At a breakpoint the JVM normally stops **all** threads. Then `/healthz` does not answer, and after some failures the kubelet **kills the container** in the middle of your session. The readiness probe also fails, so the Pod gets no traffic from the Service while it is stopped. That is fine, but send your test request straight to the Pod.

## Step 2: connect

Forward the debug port and the app port of the same Pod:

```bash
# no-run  (stays open until Ctrl+C)
kubectl port-forward -n jdbg deployment/price 5005:5005 8080:8080
```

**IntelliJ IDEA:** Run → Edit Configurations → + → *Remote JVM Debug* → host `localhost`, port `5005` → Debug.

**VS Code** (with the Java extension pack), in `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Attach to pod",
      "request": "attach",
      "hostName": "localhost",
      "port": 5005
    }
  ]
}
```

**Terminal**, with `jdb` from the JDK:

```bash
# no-run  (interactive)
jdb -attach localhost:5005 -sourcepath .
```

## Step 3: catch the request

Set a breakpoint in `price`, then send a request from another terminal:

```bash
# no-run  (needs the port-forward from step 2)
curl 'http://localhost:8080/price?q=12'
```

This is a real `jdb` session with this program, which I ran on a local JVM (shortened):

```text
> stop in App.price
Set breakpoint App.price
Breakpoint hit: "thread=HTTP-Dispatcher", App.price(), line=6 bci=0
6            int unit = 40;
HTTP-Dispatcher[1] next
HTTP-Dispatcher[1] next
8            if (quantity > 10) {
HTTP-Dispatcher[1] locals
Method arguments:
quantity = 12
Local variables:
unit = 40
total = 480
HTTP-Dispatcher[1] cont
```

After `cont`, curl gets `total 432`. The `curl` waits during the whole time; that is normal.

**The source on your laptop must be the same version as in the Pod.** Otherwise the breakpoints are on the wrong lines. Check out the Git tag of the running image first.

## Step 4: switch it off

```bash
kubectl rollout undo -n jdbg deployment/price
kubectl rollout status -n jdbg deployment/price --timeout=300s
kubectl get deployment price -n jdbg -o jsonpath='{.spec.template.spec.containers[0].env}{"\n"}'
```

The last line is empty: no debug option is left. If you deploy from Git, apply the normal file again.

## When it does not connect

| Problem | Reason |
|---|---|
| `Connection refused` on 5005 | The option is not active. Look for the `dt_socket` line in the log |
| Connects to the wrong Pod | `port-forward deployment/…` picks one. Scale to 1, or name the Pod |
| Breakpoint is never hit | Wrong source version, or another Pod got the request |
| Session dies after about 30 seconds | The liveness probe killed the container |
| App does not start at all | `suspend=y`: it waits for you |
| Local variables are missing | Compiled without `-g` |
| `ERROR: transport error 202: bind failed` | Port already in use, or two JVMs in the Pod read the same variable |

## Safer ways in production

A breakpoint stops the app for **all** users on that Pod. Better choices there:

- **Logs and traces** (OpenTelemetry). Most bugs are found this way.
- **Thread dump:** `kubectl exec POD -- jcmd 1 Thread.print`.
- **Heap dump:** `jcmd 1 GC.heap_dump /tmp/heap.hprof`, then `kubectl cp`. It can contain passwords and customer data.
- **Java Flight Recorder:** `jcmd 1 JFR.start duration=60s filename=/tmp/rec.jfr`. Made for production, with low cost.
- A **copy** of the Pod for debugging: `kubectl debug POD --copy-to=price-debug`. Users stay on the original.

The `jcmd` ways work here because the app has process id 1 and the image is a **JDK**. A JRE image has no `jcmd`.

```bash
kubectl exec -n jdbg deployment/price -- jcmd 1 VM.version
kubectl exec -n jdbg deployment/price -- jcmd 1 Thread.print | grep 'HTTP-Dispatcher'
```

## Common mistakes

- Port 5005 in a Service, an Ingress or a LoadBalancer. This is an open door to run code in your app.
- Leaving debug mode on after the session.
- Debugging with 3 replicas and wondering why only every third request stops.
- `ENV JAVA_TOOL_OPTIONS=…jdwp…` in the Dockerfile. Then **every** environment has it, production too.

## Clean up

```bash
kubectl delete namespace jdbg
```

---

← [Private Git server with Gitea](02-gitea-private-git-server.md) | [Section overview](README.md) · [Quick view](notes.md) | [Troubleshooting guide](04-troubleshooting-guide.md) →
