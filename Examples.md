## Using SAM Local
[AWS Sam Local](https://github.com/awslabs/aws-sam-local) is a CLI tool for developing serverless applications locally. With some Go code and a CloudFormation template you can be up and running quickly.

### CloudFormation Template
Here we're using the AWS [Serverless Application Model](https://github.com/awslabs/serverless-application-model) specification which you can think of as a superset of [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html). Save the following code to `template.yml`

```yaml
AWSTemplateFormatVersion: 2010-09-09
Transform:
- AWS::Serverless-2016-10-31
Resources:
  API:
    Type: AWS::Serverless::Function
    Properties:
      Handler: main
      Runtime: go1.x
      Policies:
      - AWSLambdaExecute
      Events:
        ProxyApiRoot:
          Type: Api
          Properties:
            Path: /
            Method: ANY
        ProxyApiGreedy:
          Type: Api
          Properties:
            Path: /{proxy+}
            Method: ANY
```

### Go
We're going to write a quick "Hello, World" style app with two routes. Feel free to substitute in your own implementation here. Save this file to `main.go`

```main.go
package main

import (
	"fmt"
	"http"

	"github.com/iamatypeofwalrus/shim"
	"github.com/aws/aws-lambda-go/lambda"
)

func main() {
        http.HandleFunc("/", func(rw http.ResponseWriter, req *http.Request) {
		fmt.Fprintf(rw, "in root handler")
	})

	http.HandleFunc("/api", func(rw http.ResponseWriter, req *http.Request) {
		fmt.Fprintf(rw, "in api handler")
	})

	s := shim.New(nil)
	lambda.Start(s.Handle)
}
```

### Get dependencies
In order to build your code you'll need to pull down at least `shim` and `lambda` as they are external packages. The quasi-official dependency manager for Go is [`dep`](https://github.com/golang/dep). Install it if you haven't already and then run the following command:

```sh
dep init
```

### Build your application for Linux
Sam local runs your application in a Docker container so you'll need to build your app for Linux. That's easy enough in later version of Go.

```sh
GOOS=linux go build -o main
```

### Running Sam Local
If you haven't done so already [follow the installation instructions in the Sam Local repo](https://github.com/awslabs/aws-sam-local#installation). After you've done that you can start up your API by running the following from the command line:

```sh
sam local start-api
```

Now you can `curl` your API!

```
curl http://localhost:3000/
```

or

```
curl http://localhost:3000/api
```

Congrats! Now you can sanity check your application locally. Happy Coding :-)

## Router Examples
### `http.DefaultServeMux`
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