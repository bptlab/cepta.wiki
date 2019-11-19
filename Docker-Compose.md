## General Documentation
Docker compose is a tool written in Python which can define and run multi-container Docker applications. 
It uses a YAML file to configure the application’s services and their relationships between them. 
You create and start all the services from your configuration with a single command. This applies for all developers in the team without the communication overhead.

#### Further Knowledge can be found [here..](https://docs.docker.com/compose/)

## Example file for our project:
```
version: "3.6"
services:
  flink-jobmanager:
    image: flink:latest
    # network_mode: host
    expose:
      - 6123
    ports:
      - ${CEPTA_FLINK_JOBMANAGER_PORT}:8081
    command: jobmanager
    environment:
      # Use flink-jobmanager for bridged networks
      - JOB_MANAGER_RPC_ADDRESS=localhost

  flink-taskmanager:
    image: flink:latest
    # network_mode: host
    expose:
      - 6121
      - 6122
    
depends_on:
      - flink-jobmanager
    command: taskmanager
    environment:
      # Use flink-jobmanager for bridged networks
      - JOB_MANAGER_RPC_ADDRESS=localhost
```

## Command explanation
- version: version od docker-compose
- services: application services (docker container)
- image: the docker image regarding the service
- expose: specifies the exposed ports without publishing them to the host machine
- ports: exposes and maps ports 
- environment: add environment variables (array or dictionary)
- depends_on: defines dependencies and therefore the startup order of the docker container

More Commands are explained in the 
[Docker compose file documentation](docs.docker.com/compose/compose-file)