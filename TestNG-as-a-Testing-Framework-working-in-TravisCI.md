Structure: 
The test folder is saved in src and has the same package structure as the actual code.
The xml files which execute the test files are saved in this test folder. 

Running tests: 
- CL: mvn test
- IDEA: testng.xml (or other..)
- Travis CI is running the tests automatically when pushing to GitHub

Other Changes: 
Added the TestNG dependency in our pom.xml file. 
Maven needs the "maven-surefire-plugin"-Plugin to run the seperated test suits executing by the xml files.

Roman added some dependencies..