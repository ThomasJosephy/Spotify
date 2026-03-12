# INFO-F307 - Genie logiciel et gestion de projets : Groupe 7

## Prerequisites

- **Java**: Minimum required version is 21.

## Dependencies

This project uses the following dependencies:

- **JUnit 5** for testing.
- **JavaFX** for the graphical user interface.
- **SQLite JDBC** for managing the SQLite database.
- **JLayer** for handling MP3 audio files.

## Compile and run

To build and run the project, use the following commands:

```bash
mvn compile
mvn exec:java
```

or you can use the following command:

```bash
make
```

## Test

To run the tests, use the following commands:

```bash
mvn compile
mvn test
```

## Run .jar file

To run the .jar, firstly, download the JavaFX
21.0.6 [(https://gluonhq.com/products/javafx/)](https://gluonhq.com/products/javafx/)

then use the following command (by replacing YOUR_PATH_TO_JAVAFX by your actual path):

```bash
java --module-path YOUR_PATH_TO_JAVAFX/lib --add-modules javafx.controls,javafx.fxml,javafx.media -jar iteration4.jar 
```

For example, if your path to JavaFX 21.0.6 is `~/Downloads/javafx-sdk-21.0.6/lib`

```bash
java --module-path ~/Downloads/javafx-sdk-21.0.6/lib --add-modules javafx.controls,javafx.fxml,javafx.media -jar iteration4.jar 
```

# Javadoc Documentation

You can access the Javadoc documentation by opening the `.html` files in `target/site/apidocs/`

To generate the javadoc, you can use the following command:

```bash
mvn javadoc:javadoc -DadditionalJOption=-Xdoclint:none
```

## Team work

All documents related to the team are in [`team/`](team). You can find the following documents:

- [`ProjectExplanation.md`](team/ProjectExplanation.md) : A document detailing project tracking, feature implementation,
  technical challenges, and key design decisions, including main design patterns.
- [`BurndownChart.ods`](team/BurndownChart.ods): Burndown chart updated
- [`TasksRepartition.md`](team/TasksRepartition.md): File detailing the distribution of developer tasks for completed
  iterations.
- [`UserStoriesPoints.md`](team/UserStoriesPoints.md): Updated user stories with content details and point estimations.

## Application Demonstration

The link in [`video.md`](video.md) redirects to a video that demonstrates the main features of the application and provides an overview of the architecture.

[Watch the video on YouTube](https://youtu.be/WWFQLCM41m4)

[Watch the video on Teams](https://universitelibrebruxelles-my.sharepoint.com/:v:/g/personal/mikael_tom_ulb_be/EVUMBZGzdatNnJCcjDW5omwBM4WDfPuxhKUyR_L0CRSwlw?e=POC8Uc&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
