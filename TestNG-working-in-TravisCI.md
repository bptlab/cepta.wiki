# WARNING: We no longer use testNG, see jUnit which is very similiar

## Synopsis: 
The test folder is saved in src and has the same package structure as the actual code.
The xml files which execute the test files are saved in this test folder. 
The codestyle was adopted by the google java checkstyle config and is included in the `.idea/codeStyles/Project.xml`, so IntelliJ should automatically use this config.
The linter also formats code on every push as a pre commit hook.

## How to run and compile the binary?
- Command line: `mvn clean compile exec:java`

## How to run the tests? 
- Command line: `mvn test`
- IDEA: `testng.xml` (or other..)
- Travis CI is running the tests automatically when pushing to GitHub

## Travic.yaml
- doesn't have to be configured further
- tells travis which language the repository and other basic configurations are
- executes mavens build file
  - maven specifies the test environment and all dependencies


## How to run the linter manually?
- Command line: `mvn format`

## Dependencies: 
- `TestNG` for running tests
- `maven-surefire-plugin` plugin to run the separated test suits as specified by the xml files
- `flink-connector-kafka` for connecting to kafka
- `flink-statebackend-rocksdb` for using rocksdb as the flink state backend database

## Test scoped dependencies
- `mockito-all` for mocking in testing
- `flink-test-utils` for testing flink stuff
- `flink-runtime` and `flink-streaming` for running advanced flink tests