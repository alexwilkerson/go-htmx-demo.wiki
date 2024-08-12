# templ
[Homepage](https://templ.guide/)
* `go install github.com/a-h/templ/cmd/templ@latest`
* [VS Code extension](https://marketplace.visualstudio.com/items?itemName=a-h.templ)
* `go get github.com/a-h/templ`
* Create `internal/components/hello.templ`
```go
package components

templ hello(user string) {
  <h1>Hello, { user }!</h1>
}
```