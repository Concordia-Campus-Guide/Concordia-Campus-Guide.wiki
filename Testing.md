To run Jacoco for test coverage, ensure the following:

- Your phone/emulator is connected (this is required for instrumented tests)
- Execute `gradlew jacocoTestReport` in the root of the project (you can also execute `./gradlew testDebugUnitTest JacocoTestReport`)

This command runs unit tests and integration tests in order to get the code coverage for the whole project. Jacoco will output an html file that can be seen in the folder /app/build/reports/jacocoTestReport/html/index.html


Known errors: 

Gradle does not currently support JDK 14. Make sure that your JDK version is not 14. https://github.com/gradle/gradle/issues/10248

# System testing

To run system tests, you must first have an emulator/connected device. The tests will run on this. *To have all features enabled, you must have a Pixel 2 with API 29*

* Ensure to have an event in your Google Calendar in the Android app with a location `H-9, 937` within the upcoming hour. The format is specified in the Calendar integration wiki page.
* Also ensure to put the location of your Android emulator to `Concordia University`
* Ensure that accessibility is turned off

Then, right click the androidTest folder in Android Studio. Click run all tests.