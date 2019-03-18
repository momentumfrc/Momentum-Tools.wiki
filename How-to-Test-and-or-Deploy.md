## Setup Maven
1. Download and extract maven. Either add the `bin` folder in the extracted maven download to your `PATH` environment variable or be prepared to use the full path to the `bin\mvn` executable every time you use `mvn`
2. Open a terminal and `cd` to the project directory you're working on (the directory should contain a `pom.xml` file)
## Run Unit Tests
1. Unit tests are located in the `src\test` folder. Any public classes whose names end in `Test` will be assumed to be testcases. Unit tests are contained within these `Test` classes, in the form of methods annotated with `@Test`.
2. To run all unit tests, enter the command `mvn test`
3. More details about tests, including how to run individual unit tests, can be found on the [Maven Surefire Plugin wiki](http://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html)
## Deploy to Maven Repo
1. Decide if your changes are large enough to warrant a new version number. If not, skip to step 4
2. If you're assigning a new version number, edit the `pom.xml` file to contain your new version number. Specifically, edit the `<version>X.X</version>` line to contain the correct new version number.
3. After you update the `pom.xml` with your new version number, update the vendordeps json file with the new version number. Specifically, in the `json` folder in the root of this repository, edit the `"version": "X.XX",` line to contain the correct new version number.
4. Run `mvn deploy`. This will run all the testcases, build a new jar, and push the jar to the Maven repo located in this git repo (`mvn-repo`)
5. Run `git commit -a` to add and commit the updates, including the addition of the new jar to the Maven repo. Then `git push` your commit