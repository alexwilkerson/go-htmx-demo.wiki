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

  log.Fatal(http.ListenAndServe(":3000", sessionManager.LoadAndSave(mux)))
}
```
* Add `petname`: `go get github.com/dustinkirkland/golang-petname`
* Update `cmd/server/main.go`
```go
petname "github.com/dustinkirkland/golang-petname"
```
```go
mux.HandleFunc("GET /button", func(w http.ResponseWriter, r *http.Request) {
  user := sessionManager.GetString(r.Context(), "user")
  if user == "" {
    user = petname.Generate(2, "-")
    sessionManager.Put(r.Context(), "user", user)
  }

  count++

  sessionCount := sessionManager.GetInt(r.Context(), "count")
  sessionManager.Put(r.Context(), "count", sessionCount+1)

  w.Write([]byte(fmt.Sprintf("<p>User: %s</p><p>Global Count: %d</p><p>Session Count: %d</p>", user, count, sessionCount+1)))
})
```
# htmx Basics Cont'd
## hx-indicator
* `mkdir -p static/img folder`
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
# Alpine.js
[Homepage](https://alpinejs.dev/)
* `cd static/scripts`
* `wget -O alpine.min.js https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js`
* Add to `head` in `templates/index.html`
```html
<script defer src="/static/scripts/alpine.min.js"></script>
```
* Update `templates/index.html`
```html
<div x-data="{ error: false }">
  <button
    hx-get="/button"
    hx-swap="innerHTML"
    hx-target="#count"
    hx-trigger="load, click"
    hx-indicator="#bars"
    x-on:htmx:response-error="error = true"
  >
    Click me!
  </button>
  <img id="bars" class="htmx-indicator" src="/static/img/bars.svg" />
  <p id="count"></p>
  <p x-show="error">An error occurred!</p>
</div>
```
* [Cloak Docs](https://alpinejs.dev/directives/cloak)
* Create file `static/css/style.css`
```css
[x-cloak] { display: none !important; }
```
* Add to header in `templates/index.html`
```html
<link rel="stylesheet" href="/static/css/style.css"/>
```
* Update `templates/index.html`
```html
<p x-cloak x-show="error">An error occurred!</p>
```
# Checkpoint
https://github.com/alexwilkerson/go-htmx-demo/tree/chapter-3