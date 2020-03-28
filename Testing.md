To run Jacoco for test coverage, ensure the following:

- Your phone/emulator is connected (this is required for instrumented tests)
- Execute `gradlew jacocoTestReport` in the root of the project

This command runs unit tests and integration tests in order to get the code coverage for the whole project.


Known errors: 

Gradle does not currently support JDK 14. Make sure that your JDK version is not 14. https://github.com/gradle/gradle/issues/10248