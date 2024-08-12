# templ
[Homepage](https://templ.guide/)
## Installation
* `go install github.com/a-h/templ/cmd/templ@latest`
* [VS Code extension](https://marketplace.visualstudio.com/items?itemName=a-h.templ)
* `go get github.com/a-h/templ`
* Create `internal/components/hello.templ`
```go
package components

templ Hello(user string) {
  <h1>Hello, { user }!</h1>
}
```
* `templ generate`
* Add `/hello` route to `cmd/server/main.go`
```go
mux.HandleFunc("GET /hello", func(w http.ResponseWriter, r *http.Request) {
  user := sessionManager.GetString(r.Context(), "user")
  if user == "" {
    user = petname.Generate(2, "-")
    sessionManager.Put(r.Context(), "user", user)
  }

  components.Hello(user).Render(r.Context(), w)
})
```
## Add Task
* Add watch task to `Taskfile.tml`
```yaml
  templ-watch:
    desc: Watches and generates templ files
    cmds:
      - templ generate --watch --proxy=http://localhost:3000 --open-browser=false -v
```
* In a new terminal, run `task templ-watch`. This opens a proxy server on port `7331` by default
## Refactoring Index
* Move & rename `templates/index.html` to `internal/components/index.templ` and update
```go
package components

templ Index() {
  <!DOCTYPE html>
  <html lang="en">
    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <script src="/static/scripts/htmx.min.js"></script>
      <script defer src="/static/scripts/alpine.min.js"></script>
      <title>htmx Demo</title>
    </head>
    <body>
      <h1>htmx Demo</h1>
      <p>Hello, New York Times!</p>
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
        <img id="bars" class="htmx-indicator" src="/static/img/bars.svg"/>
        <p id="count"></p>
        <p x-cloak x-show="error">An error occurred!</p>
      </div>
    </body>
  </html>
}
```
* Update `cmd/server/main.go` `GET /` handler
```go
mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
  components.Index().Render(r.Context(), w)
}
```
## Composition
* Create file `internal/components/layouts.templ`
```go
package components

templ Base(child templ.Component, title string) {
  <!DOCTYPE html>
  <html lang="en">
    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <script src="/static/scripts/htmx.min.js"></script>
      <script defer src="/static/scripts/alpine.min.js"></script>
      <link rel="stylesheet" href="/static/css/style.css"/>
      <title>{ title }</title>
    </head>
    <body>
      @child
    </body>
  </html>
}
```
* Update `internal/components/index.templ`
```go
package components

templ Index() {
  <h1>htmx Demo</h1>
  <p>Hello, New York Times!</p>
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
    <img id="bars" class="htmx-indicator" src="/static/img/bars.svg"/>
    <p id="count"></p>
    <p x-cloak x-show="error">An error occurred!</p>
  </div>
}
```
* Update `GET /` handler in `cmd/server/main.go`
```go
mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
  c := components.Index()

  components.Base(c, "htmx Demo").Render(r.Context(), w)
}
```
## Better Composition
* Update `internal/components/layouts.templ`
```go
package components

templ Base(title string) {
  <!DOCTYPE html>
  <html lang="en">
    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <script src="/static/scripts/htmx.min.js"></script>
      <script defer src="/static/scripts/alpine.min.js"></script>
      <link rel="stylesheet" href="/static/css/style.css"/>
      <title>{ title }</title>
    </head>
    <body>
      { children... }
    </body>
  </html>
}
```
* Update `internal/components/index.templ`
```go
package components

templ Index() {
  @Base("htmx Demo") {
    <h1>htmx Demo</h1>
    <p>Hello, New York Times!</p>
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
      <img id="bars" class="htmx-indicator" src="/static/img/bars.svg"/>
      <p id="count"></p>
      <p x-cloak x-show="error">An error occurred!</p>
    </div>
  }
}
```
* Change `GET /` handler in `cmd/server/main.go` back
```go
mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
  components.Index().Render(r.Context(), w)
})
```
## Inline Scripting
* Update `internal/components/index.templ`
```go
package components

script printToConsole(s string) {
  console.log(s);
}

templ Index() {
  @Base("htmx Demo") {
    <h1>htmx Demo</h1>
    <p>Hello, New York Times!</p>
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
      <img id="bars" class="htmx-indicator" src="/static/img/bars.svg"/>
      <p id="count"></p>
      <p x-cloak x-show="error">An error occurred!</p>
      @printToConsole("Running JavaScript from a template!")
    </div>
  }
}
```
## Inline Styling
* Update `internal/components/layouts.templ`
```go
package components

css bodyClass() {
  background-color: black;
  color: white;
  font: 1.3rem Inconsolata, monospace;
}

templ Base(title string) {
  <!DOCTYPE html>
  <html lang="en">
    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <script src="/static/scripts/htmx.min.js"></script>
      <script defer src="/static/scripts/alpine.min.js"></script>
      <link rel="stylesheet" href="/static/css/style.css"/>
      <title>{ title }</title>
    </head>
    <body class={ bodyClass() }>
      { children... }
    </body>
  </html>
}
```
## Refactor
* Update `internal/components/index.templ`
```go
templ Index(user string) {
  @Base("htmx Demo") {
    <h1>htmx Demo</h1>
    @Hello(user)
```
* Remove `GET /hello` handler in `cmd/server/main.go`
* Update `GET /` handler in `cmd/server/main.go` to
```go
mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
  user := sessionManager.GetString(r.Context(), "user")
  if user == "" {
    user = petname.Generate(2, "-")
    sessionManager.Put(r.Context(), "user", user)
  }

  components.Index(user).Render(r.Context(), w)
})
```
* Add these to `.gitignore`
```text
internal/components/*.go
internal/components/*.txt
```
# Checkpoint
https://github.com/alexwilkerson/go-htmx-demo/tree/chapter-4