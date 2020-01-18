We want to use microservices that are **small**, **light** and **robust**.

On our quest to achieve this, we compiled this reference documentation for building CEPTA microservices:

#### What language do I use?
Go.

#### I love java, why should I use Go?
Go is becoming a very popular language for microservices due to it's simple nature, speed and lightweight deployment. Last but not least, properly learning Go might even get you a (cool) job ;)

#### How do I build my microservice?
We use Bazel.

#### Command line options?
Please make your service configurable using environment variables and cli options. And please use `github.com/urfave/cli/v2` ([documentation](https://github.com/urfave/cli/blob/master/docs/v2/manual.md#getting-started).