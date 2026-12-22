# Go: slices, maps, structs and interfaces

> Part of **Programming for DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

```bash
# go
go mod init example.com/types 2>/dev/null
```

## Arrays and slices

An **array** has a fixed length that is part of its type: `[3]int`. You rarely use one directly. A **slice**, `[]int`, is what you want: it can grow, like a JavaScript array or an `ArrayList`.

```go
// file: slices/main.go
package main

import (
	"fmt"
	"slices"
	"strings"
)

func main() {
	hosts := []string{"web-2", "db-1"}
	hosts = append(hosts, "web-1") // append RETURNS the new slice
	fmt.Println(len(hosts), hosts[0], hosts[1:])

	slices.Sort(hosts)
	fmt.Println(hosts, slices.Contains(hosts, "db-1"))

	var web []string // nil slice: empty and ready for append
	for _, h := range hosts {
		if strings.HasPrefix(h, "web") {
			web = append(web, h)
		}
	}
	fmt.Println(strings.Join(web, ","))

	sizes := make([]int, 0, 100) // length 0, room for 100
	fmt.Println(len(sizes), cap(sizes))

	part := hosts[:2] // looks at the SAME memory
	part[0] = "changed"
	fmt.Println(hosts[0])
	safe := slices.Clone(hosts) // a real copy
	safe[0] = "other"
	fmt.Println(hosts[0])
}
```

```bash
# go
go run ./slices
```

```text
3 web-2 [db-1 web-1]
[db-1 web-1 web-2] true
web-1,web-2
0 100
changed
changed
```

```text
slice "hosts" = pointer + length + capacity
                   |
                   v
        array:  [ web-2 | db-1 | web-1 | (free) ]
```

A slice is a small window on an array. That explains the two surprises: `part` changed `hosts`, and `append` must be assigned back, because it may have moved to a bigger array.

There is no `map` or `filter` method; a `for` loop is the normal way.

## Maps

```go
// file: maps/main.go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	ports := map[string]int{"ssh": 22, "http": 80}
	ports["https"] = 443
	delete(ports, "ssh")

	fmt.Println(ports["http"], ports["ftp"]) // a missing key gives the zero value

	if port, ok := ports["ftp"]; ok { // ok tells if it was really there
		fmt.Println("ftp is", port)
	} else {
		fmt.Println("no ftp")
	}

	count := map[string]int{} // counting needs no "if exists"
	for _, code := range []string{"200", "500", "200"} {
		count[code]++
	}
	for _, code := range slices.Sorted(maps.Keys(count)) { // loop order is random: sort
		fmt.Println(code, count[code])
	}
}
```

```bash
# go
go run ./maps
```

```text
80 0
no ftp
200 2
500 1
```

Two rules: the order of a map is **random on purpose**, and writing into a `nil` map (`var m map[string]int`) is a **panic**. Create it with `{}` or `make`.

## Structs, pointers, methods

Go has no classes. A **struct** holds the data, and **methods** are written next to it.

```go
// file: structs/main.go
package main

import "fmt"

type Server struct {
	Name string
	CPU  int
	Tags []string
	up   bool // small letter: private to the package
}

func NewServer(name string, cpu int) *Server { // the usual "constructor"
	return &Server{Name: name, CPU: cpu, up: true}
}

func (s Server) String() string { // value receiver: works on a COPY
	state := "down"
	if s.up {
		state = "up"
	}
	return fmt.Sprintf("%s (%d CPU, %s)", s.Name, s.CPU, state)
}

func (s *Server) Resize(cpu int) { // pointer receiver: changes the original
	s.CPU = cpu
}

func resizeCopy(s Server) { s.CPU = 99 } // changes only its own copy

type Database struct {
	Server // embedding: gets all fields and methods
	Engine string
}

func main() {
	web := NewServer("web-1", 2)
	web.Resize(4)
	resizeCopy(*web)
	fmt.Println(web)

	db := Database{Server: Server{Name: "db-1", CPU: 8}, Engine: "postgres"}
	db.Resize(16)
	fmt.Println(db.Name, db.CPU, db.Engine)

	a := 1
	p := &a // & = address of
	*p = 5  // * = the value there
	fmt.Println(a)
}
```

```bash
# go
go run ./structs
```

```text
web-1 (4 CPU, up)
db-1 16 postgres
5
```

**Pointers** without fear: in Java and JavaScript, objects are always passed by reference, hidden from you. In Go **everything is copied**, and a pointer (`*Server`) is how you say "the same one, please". There is no pointer arithmetic, and you never free memory; a garbage collector does.

| Function | Method |
|---|---|
| `func Resize(s *Server, cpu int)` | `func (s *Server) Resize(cpu int)` |
| Called as `Resize(web, 4)` | Called as `web.Resize(4)` |
| Belongs to a package | Belongs to a type; can fulfil an interface |

Use a **pointer receiver** when the method changes something or the struct is big. Don't mix both kinds on one type without a reason.

**Embedding is not inheritance.** `Database` *has* a `Server`, and Go forwards the calls. A function that wants a `Server` does not accept a `Database`.

## Interfaces

An **interface** lists methods. A type fulfils it **automatically** by having them. There is no `implements`.

```go
// file: ifaces/main.go
package main

import (
	"errors"
	"fmt"
	"net"
	"time"
)

type Checker interface {
	Name() string
	Check() error
}

type TCP struct{ Addr string }

func (t TCP) Name() string { return "tcp " + t.Addr }
func (t TCP) Check() error {
	conn, err := net.DialTimeout("tcp", t.Addr, time.Second)
	if err != nil {
		return err
	}
	return conn.Close()
}

type Fake struct{ Err error } // for tests: no network needed

func (f Fake) Name() string { return "fake" }
func (f Fake) Check() error { return f.Err }

func report(checks []Checker) (failed int) {
	for _, c := range checks {
		if err := c.Check(); err != nil {
			failed++
			fmt.Println("DOWN", c.Name(), "-", err)
			continue
		}
		fmt.Println("OK  ", c.Name())
	}
	return failed
}

func main() {
	l, err := net.Listen("tcp", "127.0.0.1:7001") // something to connect to
	if err != nil {
		panic(err)
	}
	defer l.Close()
	n := report([]Checker{TCP{"127.0.0.1:7001"}, TCP{"127.0.0.1:7002"}, Fake{errors.New("on purpose")}})
	fmt.Println("failed:", n)
}
```

```bash
# go
go run ./ifaces
```

```text
OK   tcp 127.0.0.1:7001
DOWN tcp 127.0.0.1:7002 - dial tcp 127.0.0.1:7002: connect: connection refused
DOWN fake - on purpose
failed: 2
```

`report` knows nothing about TCP. A new kind of check needs only the two methods. Go interfaces are **small**: the most famous one, `io.Reader`, has a single method, and files, network connections, zip streams and HTTP bodies all fulfil it. `error` is also only an interface with one method, `Error() string`.

## JSON with struct tags

```go
// file: jsondemo/main.go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

type Service struct {
	Name     string `json:"name"`
	URL      string `json:"url"`
	Replicas int    `json:"replicas,omitempty"` // left out when 0
}

func main() {
	var list []Service
	data := []byte(`[{"name":"shop","url":"http://shop","replicas":3},{"name":"pay","url":"http://pay"}]`)
	if err := json.Unmarshal(data, &list); err != nil { // & : it must fill our variable
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	fmt.Println(list[0].Name, list[0].Replicas, len(list))

	out, _ := json.Marshal(list[1])
	fmt.Println(string(out))
	fmt.Println(json.Unmarshal([]byte(`{"name": 5}`), &Service{}))
}
```

```bash
# go
go run ./jsondemo
```

```text
shop 3 2
{"name":"pay","url":"http://pay"}
json: cannot unmarshal number into Go struct field Service.name of type string
```

Only fields with a **capital letter** are read and written. A private field stays empty without any warning, which is the classic first JSON bug in Go. Kubernetes objects are exactly this: Go structs with tags.

## Common mistakes

- **Calling `append(xs, x)` without assigning it.** (The compiler catches this one.)
- **Changing the loop variable:** `for _, s := range servers { s.CPU = 4 }` changes copies. Write `servers[i].CPU = 4`.
- **Value receiver on a method that should change the struct.** It compiles and does nothing.
- **Using a nil pointer.** `var s *Server; s.CPU` is a panic, Go's NullPointerException.
- **Big interfaces written first.** Write the types, and add a small interface where a function needs one.

---

← [Go basics](09-go-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [Go: goroutines and channels](11-go-concurrency.md) →
