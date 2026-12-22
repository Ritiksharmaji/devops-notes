# Go: goroutines, channels and a URL checker

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

```bash
# go
go mod init example.com/conc 2>/dev/null
```

## Goroutines

A **goroutine** is a function that runs at the same time as the rest. You start it with the word `go`. It is much lighter than a Java platform thread: thousands are normal, because the Go runtime spreads them over a few real threads.

```go
// file: wait/main.go
package main

import (
	"fmt"
	"sync"
	"time"
)

func main() {
	start := time.Now()
	var wg sync.WaitGroup
	results := make([]string, 3)

	for i, host := range []string{"web-1", "web-2", "db-1"} {
		wg.Go(func() { // Go 1.25+: count, start, and mark as done
			time.Sleep(100 * time.Millisecond) // pretend to work
			results[i] = host + " ok"           // each one has its own place
		})
	}
	wg.Wait() // without this, main ends and kills them all
	fmt.Println(results)
	fmt.Println("faster than one by one:", time.Since(start) < 250*time.Millisecond)
}
```

```bash
# go
go run ./wait
```

```text
[web-1 ok web-2 ok db-1 ok]
faster than one by one: true
```

In code from before Go 1.25 you see the long form: `wg.Add(1)`, then `go func() { defer wg.Done(); ... }()`. It means the same.

| | JavaScript | Java | Go |
|---|---|---|---|
| Start | Call an `async` function | `executor.submit(...)`, virtual threads | `go f()` |
| Wait for all | `await Promise.all(...)` | `future.get()` | `wg.Wait()` |
| Pass results | Return value of the promise | `Future`, `BlockingQueue` | **Channel** |
| Several CPU cores | No (one thread, plus workers) | Yes | Yes |

## Data races

Two goroutines that change the same variable without protection are a **data race**: the result is wrong, sometimes. Protect it with a mutex, or an atomic counter.

```go
// file: race/main.go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	var mu sync.Mutex
	count := map[string]int{}

	for range 1000 {
		wg.Go(func() {
			mu.Lock()
			defer mu.Unlock()
			count["requests"]++ // only one at a time
		})
	}
	wg.Wait()
	fmt.Println(count["requests"])
}
```

```bash
# go
go run ./race
```

```text
1000
```

Without the lock, this program usually stops with `fatal error: concurrent map writes`. For quieter races, run your tests with **`go test -race`**. It needs a C compiler, so use the normal `golang` image for it, not the alpine one.

## Channels

A **channel** is a pipe between goroutines. One sends with `ch <- x`, another receives with `<-ch`. Go's advice: don't share memory and lock it; **pass the data along**.

```go
// file: chans/main.go
package main

import (
	"fmt"
	"time"
)

func main() {
	ch := make(chan string) // no buffer: the sender waits for a receiver
	go func() {
		for _, step := range []string{"build", "test", "deploy"} {
			ch <- step
		}
		close(ch) // "nothing more comes"; only the sender closes
	}()
	for step := range ch { // ends when the channel is closed
		fmt.Println("done:", step)
	}

	slow := make(chan string, 1) // room for one value
	go func() {
		time.Sleep(2 * time.Second)
		slow <- "answer"
	}()
	select { // takes whichever is ready first
	case msg := <-slow:
		fmt.Println(msg)
	case <-time.After(100 * time.Millisecond):
		fmt.Println("timeout")
	}
}
```

```bash
# go
go run ./chans
```

```text
done: build
done: test
done: deploy
timeout
```

If everybody waits and nobody can go on, Go notices when *all* goroutines sleep:

```go
// file: dead/main.go
package main

func main() {
	ch := make(chan int)
	ch <- 1 // nobody will ever receive this
}
```

```bash
# go
go run ./dead 2>&1 | head -4 || true
```

```text
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan send]:
main.main()
```

## A concurrent URL checker

Now everything together: the Go version of the [health checker](08-tool-health-checker.md). Its structure is the **worker pool**, the most used pattern in Go tools:

```text
             jobs channel               results channel
 main  --> [url url url url] --> worker 1 --\
                             --> worker 2 ----> [result result] --> main prints
                             --> worker 3 --/
```

A fixed number of workers matters. With one goroutine per URL and 10 000 URLs, you would attack your own network.

```go
// file: check/check.go
// Package check tests URLs with a limited number of workers.
package check

import (
	"context"
	"fmt"
	"net/http"
	"sync"
	"time"
)

type Result struct {
	URL    string
	Status int
	Err    error
	Took   time.Duration
}

func (r Result) OK() bool { return r.Err == nil && r.Status < 400 }

func one(ctx context.Context, client *http.Client, url string) Result {
	start := time.Now()
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return Result{URL: url, Err: err}
	}
	resp, err := client.Do(req)
	if err != nil {
		return Result{URL: url, Err: err, Took: time.Since(start)}
	}
	defer resp.Body.Close() // forgetting this leaks connections
	return Result{URL: url, Status: resp.StatusCode, Took: time.Since(start)}
}

// All checks every URL and returns the results in the order they finish.
func All(ctx context.Context, urls []string, workers int, timeout time.Duration) <-chan Result {
	client := &http.Client{Timeout: timeout}
	jobs := make(chan string)
	results := make(chan Result)

	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for url := range jobs { // until jobs is closed
				results <- one(ctx, client, url)
			}
		})
	}
	go func() { // hand out the work
		defer close(jobs)
		for _, u := range urls {
			select {
			case jobs <- u:
			case <-ctx.Done(): // stop early, e.g. after Ctrl+C
				return
			}
		}
	}()
	go func() { // when all workers are finished, tell the reader
		wg.Wait()
		close(results)
	}()
	return results
}

func (r Result) String() string {
	if r.Err != nil {
		return fmt.Sprintf("DOWN %s: %v", r.URL, r.Err)
	}
	word := "OK  "
	if !r.OK() {
		word = "DOWN"
	}
	return fmt.Sprintf("%s %s: HTTP %d", word, r.URL, r.Status)
}
```

```go
// file: cmd/urlcheck/main.go
package main

import (
	"context"
	"flag"
	"fmt"
	"os"
	"os/signal"
	"time"

	"example.com/conc/check"
)

func main() {
	workers := flag.Int("workers", 5, "checks at the same time")
	timeout := flag.Duration("timeout", 5*time.Second, "limit for one check")
	flag.Parse()
	if flag.NArg() == 0 || *workers < 1 {
		fmt.Fprintln(os.Stderr, "usage: urlcheck [-workers N] [-timeout 5s] URL...")
		os.Exit(2)
	}

	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt) // Ctrl+C
	defer stop()

	failed := 0
	for r := range check.All(ctx, flag.Args(), *workers, *timeout) {
		fmt.Println(r)
		if !r.OK() {
			failed++
		}
	}
	fmt.Printf("%d checked, %d down\n", flag.NArg(), failed)
	if failed > 0 || ctx.Err() != nil {
		os.Exit(1)
	}
}
```

The test starts a real HTTP server inside the test, with `httptest`. No internet is needed.

```go
// file: check/check_test.go
package check

import (
	"context"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"
)

func TestAll(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/broken":
			w.WriteHeader(http.StatusServiceUnavailable)
		case "/slow":
			time.Sleep(300 * time.Millisecond)
		}
	}))
	defer srv.Close()

	want := map[string]bool{"/": true, "/broken": false, "/slow": false}
	var urls []string
	for path := range want {
		urls = append(urls, srv.URL+path)
	}
	seen := 0
	for r := range All(context.Background(), urls, 2, 100*time.Millisecond) {
		seen++
		if path := r.URL[len(srv.URL):]; r.OK() != want[path] {
			t.Errorf("%s: OK = %v, want %v (%v)", path, r.OK(), want[path], r.Err)
		}
	}
	if seen != len(want) {
		t.Errorf("got %d results, want %d", seen, len(want))
	}
}
```

```bash
# go
go vet ./...
go test ./check | cut -f1,2
CGO_ENABLED=0 go build -o urlcheck ./cmd/urlcheck
```

```text
ok  	example.com/conc/check
```

Try it against a local server, again a few lines of Go:

```go
// file: cmd/fake/main.go
package main

import (
	"net/http"
	"time"
)

func main() {
	http.HandleFunc("/ok", func(w http.ResponseWriter, r *http.Request) {})
	http.HandleFunc("/broken", func(w http.ResponseWriter, r *http.Request) { w.WriteHeader(503) })
	http.HandleFunc("/slow", func(w http.ResponseWriter, r *http.Request) { time.Sleep(3 * time.Second) })
	http.ListenAndServe("127.0.0.1:8060", nil)
}
```

```bash
# go
go build -o fake ./cmd/fake
(./fake >/dev/null 2>&1 &)
sleep 1
./urlcheck -workers 1 -timeout 500ms http://localhost:8060/ok http://localhost:8060/broken \
  http://localhost:8060/slow http://localhost:9999/ || echo "exit code $?"
```

```text
OK   http://localhost:8060/ok: HTTP 200
DOWN http://localhost:8060/broken: HTTP 503
DOWN http://localhost:8060/slow: Get "http://localhost:8060/slow": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
DOWN http://localhost:9999/: Get "http://localhost:9999/": dial tcp [::1]:9999: connect: connection refused
4 checked, 3 down
exit code 1
```

With `-workers 1` the order is that of the input. With more workers, the fastest answer comes first.

Points to remember from this program:

- **Who closes what?** The sender closes `jobs`; `results` is closed when all senders (the workers) are done.
- **`context`** carries "please stop" through all calls. You find it as first parameter in nearly every Go library.
- **One `http.Client` for all**, with a timeout. The default client has **no** timeout.

## Put it in a tiny image

The program needs no operating system around it, so the image can be almost empty:

```dockerfile
FROM golang:1.25-alpine AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /urlcheck ./cmd/urlcheck

FROM scratch
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /urlcheck /urlcheck
USER 65534
ENTRYPOINT ["/urlcheck"]
```

The certificates are needed for `https://`. More about multi-stage builds: [Docker](../../03-docker/README.md).

## Go or Python?

| Task | Take |
|---|---|
| 50-line automation, API calls, reports | Python |
| Data and quick changes on a server | Python |
| A tool for colleagues on Mac, Windows and Linux | Go: one file per system |
| Thousands of connections, an agent on every server | Go |
| Kubernetes operator, Terraform provider | Go |

## Common mistakes

- **Not waiting.** When `main` ends, all goroutines end.
- **A goroutine that waits forever** on a channel nobody reads: a **goroutine leak**. Memory grows slowly. Give each goroutine a way to stop (`close`, `context`).
- **Closing a channel twice, or sending on a closed one.** Both are panics.
- **No limit.** Use a worker pool.
- **Concurrency where it is not needed.** Write the simple loop first, and measure.

---

← [Go: slices, maps, structs, interfaces](10-go-types.md) | [Section overview](README.md) · [Quick view](notes.md)
