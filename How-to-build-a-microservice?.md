We want to use microservices that are **small**, **light** and **robust**.

On our quest to achieve this, we compiled this reference documentation for building CEPTA microservices:

#### What language do I use?
Go.

#### I love java, why should I use Go?
Go is becoming a very popular language for microservices due to it's simple nature, speed and lightweight deployment. Last but not least, properly learning Go might even get you a (cool) job ;)

#### How do I build my microservice?
We use Bazel.

#### Command line options?
Please make your service configurable using environment variables and cli options. And please use [github.com/urfave/cli/v2](https://github.com/urfave/cli/blob/master/docs/v2/manual.md#getting-started). Please make sure your service does allow configuration of at least the following parameters via cli and environment variables:
- log level (always default to `Info`)
- service port (always default to 80)
- if applicable: database connection parameters (host, port, user, password, dbname...)

**Tip:** When you run your service with the default cli options, you will likely receive a permission error when your service tries to bind to port 80. In this case, just make use of your new cli parameter like in this example:
```bash
bazel run //aux/producers/traindataproducer -- --port 8080
```

#### Logging?
We do love useful logging! Please use [github.com/sirupsen/logrus](). Using it is just as using the standard `log` library when you import aliased as log:
```go
import log "github.com/sirupsen/logrus"
```

#### Can we do better than logging?
Yes we can! You can use [github.com/uber/jaeger-client-go]() to allow debugging and production monitoring using the distributed `opentracing` system. We might soon add a `jaeger` tracing collector to our infrastructure that will collect your logs.