# SCS
[Homepage](https://github.com/alexedwards/scs)
* `go get github.com/alexedwards/scs/v2`
* Update `cmd/server/main.go`
```go
package main

import (
	"fmt"
	"log"
	"net/http"
	"time"

	"github.com/alexedwards/scs/v2"
)

func main() {
	count := 0
	sessionManager := scs.New()
	sessionManager.Lifetime = 24 * time.Hour

	mux := http.NewServeMux()

	mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "./templates/index.html")
	})

	mux.HandleFunc("GET /button", func(w http.ResponseWriter, r *http.Request) {
		count++

		sessionCount := sessionManager.GetInt(r.Context(), "count")
		sessionManager.Put(r.Context(), "count", sessionCount+1)

		w.Write([]byte(fmt.Sprintf("<p>Global Count: %d</p><p>Session Count: %d</p>", count, sessionCount+1)))
	})

	mux.Handle("GET /static/*",
		http.StripPrefix("/static/",
			http.FileServer(
				http.Dir("./static"),
			),
		),
	)

	log.Fatal(http.ListenAndServe(":7331", sessionManager.LoadAndSave(mux)))
}
```
# htmx Basics Cont'd
## hx-indicator
* `mkdir `static/img` folder
* `cd static/img`
* `wget https://htmx.org/img/bars.svg`
* Update `templates/index.html`
```html
<button
  hx-get="/button"
  hx-swap="innerHTML"
  hx-target="#count"
  hx-trigger="load, click"
  hx-indicator="#bars"
>
  Click me!
</button>
<img id="bars" class="htmx-indicator" src="/static/img/bars.svg" />
```