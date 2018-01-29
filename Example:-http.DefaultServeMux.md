Go's standard library provides a solid implementation of a router out of the box and `shim` interacts with it pretty naturally.

```go
package main

import (
  "fmt"
  "net/http"

  "github.com/aws/aws-lambda-go/lambda"

  "github.com/iamatypeofwalrus/shim"
)

func main() {
  // Shim works with the http.DefaultServeMux. Create routes and handlers against the router as normal.
  http.HandleFunc("/", func(w http.ResponseWriter, req *http.Request) {
    fmt.Fprint(w, "hello, world")
  })

  // Simply pass nil to shim to use the http.DefaultServeMux
  s := shim.New(nil)

  lambda.Start(s.Handle)
}
```