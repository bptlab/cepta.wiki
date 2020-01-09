We want to decide which programming language we use for our backend. Therefore we want to save time and trouble later on and research beforehand which needed libraries all of the languages already integrate.

We will need the following libraries for sure:

Library | Available in Go | Available in nodeJS | Available in Rust
--------- | ----------------- | --------------------- | ------------------- |
SQL (Async)         | Yes | Yes | Yes 
gRPC / HTTP2        | Yes | Yes | Yes (under development grpc-rust) 
GraphQL         | Yes | Yes | Yes (ex. juniper)
JSON         | Yes | Yes | Yes
WebSockets         | Yes | Yes | Yes
AVRO?        | Yes | Yes | Yes


**We decided on going with GO at first because it is gaining a lot of popularity (especially in the cloud native microservice environment) and all the needed libraries seem to be well developed**