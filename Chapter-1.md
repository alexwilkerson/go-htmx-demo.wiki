# Steps

## Init
- `mkdir demo`
- `cd demo`
- `go mod init`
- `touch main.go`

## Air
https://github.com/air-verse/air
- `go install github.com/air-verse/air@latest`
- `air init`
- `air`
- Create `cmd/server/main.go`
```go
package main

import (
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("Hello, New York Times!"))
	})

	log.Fatal(http.ListenAndServe(":3000", nil))
}
```
