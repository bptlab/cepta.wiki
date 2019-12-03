#### But what even is `docker-compose`?

`docker-compose` is a handy `python` tool officially maintained by docker that allows to define and run multi-container docker applications.
It uses a `YAML` files to configure an application’s services and their relationships between them. 
You create and start all the services from your configuration with a single command. This applies for all developers in the team without the communication overhead and can be useful for streamlining the development environment. See the [documentation](https://docs.docker.com/compose/) to learn more.

#### Example
```
version: "3.6"
services:
  flink-jobmanager:
    image: flink:latest
    # network_mode: host
    expose:
      - 6123
    ports:
      - ${CEPTA_FLINK_JOBMANAGER_PORT}:6123
      - ${CEPTA_FLINK_JOBMANAGER_UI_PORT}:8081
    command: jobmanager
    environment:
      # Use "flink-jobmanager" for bridged networks, "localhost" for network mode
      JOB_MANAGER_RPC_ADDRESS: flink-jobmanager

  flink-taskmanager:
    image: flink:latest
    # network_mode: host
    expose:
      - 6121
      - 6122
    #ports:
    #  - ${CEPTA_FLINK_TASKMANAGER_PORT_1}:6121
    #  - ${CEPTA_FLINK_TASKMANAGER_PORT_2}:6122
    depends_on:
      - flink-jobmanager
    command: taskmanager
    environment:
      # Use "flink-jobmanager" for bridged networks, "localhost" for network mode
      JOB_MANAGER_RPC_ADDRESS: flink-jobmanager
```

#### Explanation
- `version`: version of docker-compose YAML specification
- `services`: application services
- `image`: the docker image to be used for the service. Can be built or pulled from [docker hub](https://hub.docker.com/)
- `expose`: specifies the exposed ports without publishing them to the host machine
- `ports`: exposes and maps ports between host and docker network
- `environment`: set environment variables inside the container (array or dictionary)
- `depends_on`: defines dependencies and therefore the startup order of the docker container

See the [docker compose file documentation](docs.docker.com/compose/compose-file) for more explanations.