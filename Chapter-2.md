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
  <p>Hello, New York Times!"</p>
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
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "./templates/index.html")
	})

	log.Fatal(http.ListenAndServe(":3000", nil))
}
```