## Synopsis: 
The test folder is saved in src and has the same package structure as the actual code.
The xml files which execute the test files are saved in this test folder. 
The codestyle was adopted by the google java checkstyle config and is included in the `.idea/codeStyles/Project.xml`, so IntelliJ should automatically use this config.
The linter also formats code on every push as a pre commit hook.

## How to run the tests? 
- Command line: `mvn test`
- IDEA: `testng.xml` (or other..)
- Travis CI is running the tests automatically when pushing to GitHub

## How to run the linter manually?
- Command line: 


Other Changes: 
Added the TestNG dependency in our `pom.xml` file. 
Maven needs the "maven-surefire-plugin"-Plugin to run the separated test suits as specified by the xml files.
Additional dependencies