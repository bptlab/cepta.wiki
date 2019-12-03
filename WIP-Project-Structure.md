#### CEPTA Project Structure

This document aims to gather insights into the ever evolving architectural and organizational structure of the CEPTA project.

#### Why do we need a good structure?
Already as of now, CEPTA consists of multiple (interdependent) smaller services and we continue to strive for modularity in our design. Complexity arises because those services often share some data (schemas and models) or business logic (abstract base classes, utility functions) but need to be separately developed and deployed.

One monolithic java application with deep packages is ugly and does not scale well.

#### Our current solution (WIP)
Because we are using `maven` as our build tool, it made sense to use maven modules to encapsulate components. Basically, multi-module `maven` projects 

#### Structural components (WIP)
As of now 

#### Considerations
There is the possibility to further outsource some modules into their own repositories and link them using [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). 