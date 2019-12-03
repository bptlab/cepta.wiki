#### CEPTA Project Structure

This document aims to gather insights into the ever evolving architectural and organizational structure of the CEPTA project.

#### Why do we need a good structure?
Already as of now, CEPTA consists of multiple (interdependent) smaller services and we continue to strive for modularity in our design. Complexity arises because those services often share some data (schemas and models) or business logic (abstract base classes, utility functions) but need to be separately developed and deployed. **One monolithic java application with deep packages is ugly and does not scale well.**

#### Our current solution (WIP)
Because we are using `maven` as our build tool, it made sense to use **maven modules** to encapsulate components. Basically, multi-module `maven` projects consist of a *parent* or *root* `pom.xml` with the `pom` packaging type (instead of the usual `jar`):
```
<groupId>org.bptlab.cepta</groupId>
<artifactId>cepta</artifactId>
<version>1.0</version>
<packaging>pom</packaging>
```
Each parent module then declares its submodules:
```
<modules>
  <module>anubis</module>
  <module>core</module>
  <module>utils</module>
  <module>schemas</module>
  <module>producers</module>
  <module>frontend</module>
  <module>config</module>
</modules>
```
Each submodule declares it is a child of it's parent:
```
<parent>
  <groupId>org.bptlab.cepta</groupId>
  <artifactId>cepta</artifactId>
  <version>1.0</version>
</parent>

<artifactId>cepta-utils</artifactId>
<version>1.0</version>
<packaging>jar</packaging>
```
For instructions on how to build the project, see the [README](https://github.com/bptlab/cepta/blob/master/README.md). For more in depth documentation, see this [documentation](https://maven.apache.org/guides/mini/guide-multiple-modules.html).

#### Structural components (WIP)
As of now, these are the modules:

| Module | Description
|--------|--------------
| anubis | Backend for the cepta web interface
| core | Stream processing core for the cepta transport monitoring platform
| utils | Common utility functions used by cepta services
| schemas | Collection of shared schemas used by cepta services
| producers | Collection of producers for the cepta streaming pipeline
| frontend | Webpack based frontend for the cepta web interface
| config | Common configuration files shared by cepta services
 
#### Considerations
There is the possibility to further outsource some modules into their own repositories and link them using [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). 