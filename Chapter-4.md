# templ
[Homepage](https://templ.guide/)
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