# Init
* `mkdir go-htmx-demo`
* `cd go-htmx-demo`
* `git init`
* `go mod init`

# Create Server
* Create `cmd/server/main.go`
```go
package main

import (
  "log"
  "net/http"
)

func main() {
  http.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello, New York Times!"))
  })

  log.Fatal(http.ListenAndServe(":3000", nil))
}
```

# Air
[Homepage](https://github.com/air-verse/air)
* `go install github.com/air-verse/air@latest`
* `air init`
* Edit `.air.toml`
```toml
cmd = "go build -o ./tmp/main ./cmd/server/"
```
```toml
exclude_dir = ["node_modules", "assets", "tmp", "vendor", "testdata"]
```
```toml
include_ext = ["go", "html"]
```

# Task
[Homepage](https://taskfile.dev)
* `brew install go-task` OR `go install github.com/go-task/task/v3/cmd/task@latest`
* Create `Taskfile.yml`
```yaml
version: '3'

tasks:
  watch:
    desc: Watches go files and runs the server
    cmds:
      - air
```
* Run `task watch`
# Chapter 1 Checkpoint
https://github.com/alexwilkerson/go-htmx-demo/tree/chapter-1