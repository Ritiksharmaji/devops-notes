# Go basics

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why Go in DevOps

Docker, Kubernetes, Terraform, Prometheus and Helm are written in **Go**. Three reasons, which also help you:

- **One file to deploy.** `go build` makes a single program with everything inside. No runtime on the server, no `node_modules`, no JVM.
- **Fast start and small memory use**, good for command-line tools and containers.
- **Concurrency is part of the language** ([topic 11](11-go-concurrency.md)).

Do you need it? For most DevOps jobs, Python and Bash come first. Go is useful to read the tools you work with, and for writing Kubernetes operators, Terraform providers and fast CLIs.

A new version comes about every six months, and the newest **two** are supported (in December 2026: 1.26 and 1.27). The examples here ran on 1.25; Go keeps old code working (the "Go 1 promise").

## First program

```bash
# go
go version | cut -d' ' -f3 | cut -d. -f1,2
go mod init example.com/notes
cat go.mod
```

```text
go1.25
go: creating new go.mod: module example.com/notes
module example.com/notes

go 1.25.14
```

`go.mod` is Go's `package.json`: the module name, the Go version, and later the dependencies. `go.sum` holds the checksums.

```go
// file: hello/main.go
package main // a program is always package main

import (
	"fmt"
	"os"
)

func main() { // the start
	name := "world"
	if len(os.Args) > 1 {
		name = os.Args[1]
	}
	fmt.Println("hello,", name)
}
```

```bash
# go
go run ./hello asha                    # compile and start, for development
go build -o hello.bin ./hello          # make the program
./hello.bin
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -o hello.exe ./hello    # for another system
ls hello.bin hello.exe
gofmt -l .                             # lists badly formatted files: none
go vet ./hello                         # finds suspicious code
```

```text
hello, asha
hello, world
hello.bin
hello.exe
```

Cross-compiling with two variables is a big reason why DevOps tools use Go. And `gofmt` ends all discussions about style: there is only one.

## Variables, constants, types

```go
// file: vars/main.go
package main

import (
	"fmt"
	"strconv"
	"time"
)

const maxRetries = 3 // known when compiling

const ( // iota counts up: 0, 1, 2 (Go has no enum)
	Low = iota
	Medium
	High
)

func main() {
	var host string = "web-1" // the long form
	var port = 8080           // type is found by itself
	load := 0.75              // short form, only inside functions
	var tries int             // no value: gets the ZERO VALUE
	var owner string

	fmt.Println(host, port, load, tries, owner == "", maxRetries, High)
	fmt.Printf("%T %T %v %q\n", port, load, port, host)

	total := float64(port) * load // numbers are never mixed by themselves
	fmt.Println(total)

	n, err := strconv.Atoi("42") // text to number can fail
	fmt.Println(n+1, err)

	wait := 1500 * time.Millisecond // times have their own type
	fmt.Println(wait)
}
```

```bash
# go
go run ./vars
```

```text
web-1 8080 0.75 0 true 3 2
int float64 8080 "web-1"
6060
43 <nil>
1.5s
```

- **`:=`** creates a variable; **`=`** changes an existing one.
- There is **no "undefined"**. A variable without a value gets the **zero value**: `0`, `""`, `false`, or `nil`.
- An **unused variable or import is a compile error**. Annoying on day one, useful afterwards.
- Types: `int`, `int64`, `float64`, `string`, `bool`, `byte`, `rune` (one Unicode character). `any` can hold every type.

## if, for, switch

```go
// file: flow/main.go
package main

import "fmt"

func main() {
	used := 87
	if used >= 90 { // no ( ), but { } always
		fmt.Println("critical")
	} else if used >= 80 {
		fmt.Println("warning")
	}

	for i := 0; i < 3; i++ { // there is only "for", no while
		fmt.Print(i, " ")
	}
	for i := range 3 { // the same, since Go 1.22
		fmt.Print(i, " ")
	}
	n := 1
	for n < 100 { // this is "while"
		n *= 3
	}
	fmt.Println(n)

	for i, host := range []string{"web-1", "db-1", "web-2"} {
		if host == "db-1" {
			continue
		}
		fmt.Println(i, host)
	}

	switch status := 503; { // no break needed: only one case runs
	case status >= 500:
		fmt.Println("server error")
	case status >= 400:
		fmt.Println("client error")
	default:
		fmt.Println("ok")
	}
}
```

```bash
# go
go run ./flow
```

```text
warning
0 1 2 0 1 2 243
0 web-1
2 web-2
server error
```

Operators are those of Java and JavaScript (`+ - * / % == != && || !`). Go has no `? :`, and `i++` is a statement, so `x = i++` is not possible.

## Functions and errors

A function can return **several values**. Go uses this for its most visible habit: the last value is an **`error`**, and you check it at once. There is no `try / catch`.

```go
// file: errs/main.go
package main

import (
	"errors"
	"fmt"
	"os"
	"strconv"
)

var ErrRange = errors.New("port must be 1-65535")

func parsePort(text string) (int, error) {
	port, err := strconv.Atoi(text)
	if err != nil {
		return 0, fmt.Errorf("parse port %q: %w", text, err) // %w wraps the cause
	}
	if port < 1 || port > 65535 {
		return 0, ErrRange
	}
	return port, nil // nil = no error
}

func readConfig(path string) (string, error) {
	f, err := os.Open(path)
	if err != nil {
		return "", err
	}
	defer f.Close() // runs when the function ends, whatever happens
	buf := make([]byte, 100)
	n, err := f.Read(buf)
	return string(buf[:n]), err
}

func main() {
	for _, text := range []string{"8080", "99999", "http"} {
		port, err := parsePort(text)
		switch {
		case errors.Is(err, ErrRange):
			fmt.Println("out of range:", text)
		case err != nil:
			fmt.Println("error:", err)
		default:
			fmt.Println("ok:", port)
		}
	}
	if _, err := readConfig("missing.conf"); errors.Is(err, os.ErrNotExist) {
		fmt.Fprintln(os.Stderr, "no config:", err)
		os.Exit(2)
	}
}
```

```bash
# go
go build -o errs.bin ./errs
./errs.bin || echo "exit code $?"
```

```text
ok: 8080
out of range: 99999
error: parse port "http": strconv.Atoi: parsing "http": invalid syntax
no config: open missing.conf: no such file or directory
exit code 2
```

| | Java / JavaScript / Python | Go |
|---|---|---|
| Report a problem | `throw`, `raise` | `return ..., err` |
| Handle it | `catch`, `except` somewhere above | `if err != nil` right here |
| Clean up | `finally`, `with` | `defer` |
| Look for a certain error | Class of the exception | `errors.Is`, `errors.As` |
| Program bug, can't go on | Unchecked exception | `panic` (not for normal errors) |

It is more typing. In return, you see every place that can fail. Add text when you pass an error up (`"parse port: %w"`), so the final message reads like a path to the cause.

(With `go run`, a failing program always gives exit code 1. That is why this example builds first.)

## Packages

- A **package** is a folder. All its files share their names without imports.
- **Capital letter = public.** `Check` can be used from outside, `check` can't. There is no `public` keyword.
- Import path = module name + folder: `example.com/notes/checks`.
- Code in a folder called `internal/` can be used only by the module itself.

```go
// file: checks/checks.go
// Package checks has small helpers.
package checks

// TooFull reports if a disk needs attention.
func TooFull(used int) bool { return used > limit }

const limit = 80 // private: small letter
```

```go
// file: checks/checks_test.go
package checks

import "testing"

func TestTooFull(t *testing.T) {
	cases := map[int]bool{10: false, 80: false, 81: true}
	for used, want := range cases {
		if got := TooFull(used); got != want {
			t.Errorf("TooFull(%d) = %v, want %v", used, got, want)
		}
	}
}
```

```bash
# go
go test ./checks | cut -f1,2
```

```text
ok  	example.com/notes/checks
```

Tests are built in: a file `*_test.go`, a function `TestXxx`, and `go test ./...` for everything. The list of cases above is called a **table test**, and you will see it in every Go project.

To add a library: `go get github.com/spf13/cobra@latest`, then `go mod tidy`. Many tools need none, because the standard library already has HTTP, JSON, flags and tests.

## Common mistakes

- **Ignoring an error** with `_`. The next line then works with a zero value.
- **`:=` inside an `if` block** creates a *new* variable; the outer one keeps its old value.
- **Expecting exceptions.** If you don't check `err`, nothing happens and nothing is printed.
- **Fighting `gofmt`.** Let the editor run it on save.

---

← [Tool 2: health checker](08-tool-health-checker.md) | [Section overview](README.md) · [Quick view](notes.md) | [Go: slices, maps, structs, interfaces](10-go-types.md) →
