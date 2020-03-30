To run Jacoco for test coverage, ensure the following:

- Your phone/emulator is connected (this is required for instrumented tests)
- Execute `gradlew jacocoTestReport` in the root of the project (you can also execute `./gradlew testDebugUnitTest JacocoTestReport`)

This command runs unit tests and integration tests in order to get the code coverage for the whole project. Jacoco will output an html file that can be seen in the folder /app/build/reports/jacocoTestReport/html/index.html


Known errors: 

Gradle does not currently support JDK 14. Make sure that your JDK version is not 14. https://github.com/gradle/gradle/issues/10248