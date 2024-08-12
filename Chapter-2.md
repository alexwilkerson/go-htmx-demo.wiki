# Create Go Template
* Create `templates/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>htmx Demo</title>
</head>
<body>
  <h1>htmx Demo</h1>
  <p>Hello, New York Times!</p>
</body>
</html>
```
* Update `cmd/server/main.go`
```go
package main

import (
  "log"
  "net/http"
)

func main() {
  http.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
    http.ServeFile(w, r, "./templates/index.html")
  })

  log.Fatal(http.ListenAndServe(":3000", nil))
}
```
# htmx Basics
[Homepage](https://htmx.org/)
## Setup
* Make `static/scripts` folder
* `cd static/scripts`
* `wget https://unpkg.com/htmx.org@2.0.1/dist/htmx.min.js`
* Add to `head` in `templates/index.html`
```html
<script src="/static/scripts/htmx.min.js"></script>
```
* Update `cmd/server/main.go`
```go
package main

import (
  "log"
  "net/http"
)

func main() {
  http.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
    http.ServeFile(w, r, "./templates/index.html")
  })

  http.HandleFunc("GET /button", func(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("<p>Button clicked</p>"))
  })

  http.Handle("GET /static/*",
    http.StripPrefix("/static/",
      http.FileServer(
        http.Dir("./static"),
      ),
    ),
  )

  log.Fatal(http.ListenAndServe(":3000", nil))
}
```
## hx-get & hx-swap
* Add to `templates/index.html`
```html
<button hx-get="/button" hx-swap="outerHTML">Click me!</button>
```
## hx-target
* Update `templates/index.html`
```html
<p id="hello">Hello, New York Times!"</p>
<button hx-get="/button" hx-target="#hello">Click me!</button>
```
## hx-trigger
* Update `templates/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="/static/scripts/htmx.min.js"></script>
  <title>htmx Demo</title>
</head>
<body>
  <h1>htmx Demo</h1>
  <p>Hello, New York Times!</p>
  <button
    hx-get="/button"
    hx-swap="innerHTML"
    hx-target="#count"
    hx-trigger="load, click"
  >
    Click me!
  </button>
  <p id="count"></p>
</body>
</html>
```
* Update `cmd/server/main.go`
```go
package main

import (
  "fmt"
  "log"
  "net/http"
)

func main() {
  count := 0

  http.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
    http.ServeFile(w, r, "./templates/index.html")
  })

  http.HandleFunc("GET /button", func(w http.ResponseWriter, r *http.Request) {
    count++

    w.Write([]byte(fmt.Sprintf("<p>Count: %d</p>", count)))
  })

  http.Handle("GET /static/*",
    http.StripPrefix("/static/",
      http.FileServer(
        http.Dir("./static"),
      ),
    ),
  )

  log.Fatal(http.ListenAndServe(":7331", nil))
}
```
# Checkpoint
https://github.com/alexwilkerson/go-htmx-demo/tree/chapter-2