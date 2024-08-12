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

	c := components.Hello(user)
	c.Render(r.Context(), w)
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