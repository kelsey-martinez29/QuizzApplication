# Echo Quiz

JavaFX desktop quiz application for practicing quiz-taking, user accounts, and quiz administration.

This repository is Kelsey Martinez's copy of **Echo Quiz**, a Java fundamentals project. The GitHub repository description presents it as a quiz application for practicing programming fundamentals. The running app opens a login window titled **Home**, then routes users into quiz or admin screens. Quiz titles and questions are loaded from a PostgreSQL database; they are not hardcoded in the source.

![Echo Quiz home window](docs/images/app-window.png)

## What the application does

- **Home / login.** Users enter a username and password. Empty fields are rejected. Successful login looks up the account in PostgreSQL and opens either the quiz home page or the admin panel, depending on the stored role.
- **Registration.** New users provide a username, email, and password. The form checks required fields, matching passwords, a simple email pattern, minimum lengths, and whether the username or email is already taken. An optional admin registration path exists.
- **Quiz home.** After a student login, the app lists active quizzes from the database. A quiz can be started from that list. If the user already has a result for that quiz, the app asks whether to retake it.
- **Quiz session.** Questions are multiple choice with options A–D. The session shuffles question order, keeps a 10-minute timer, lets the user move previous/next, and submits automatically when time expires. The score is shown and written to the `results` table.
- **Admin panel.** Admin users can view registered users, create/edit/deactivate quizzes, add/edit/delete questions, and review scores for a selected quiz.
- **About, Credits, Social, and Contact.** These screens describe the team, open project social links in a browser, and send a contact-form message over SMTP.

Passwords are stored as SHA-256 hashes. Login, registration, quiz loading, and result saving use JDBC `PreparedStatement` queries.

## Java concepts demonstrated

This is a fundamentals project. The code actually uses:

- **Object-oriented design:** JavaFX controllers, a `Launcher` entry point, an `Application` subclass, and nested model classes such as `Question`, `User`, `Quiz`, and `Result`
- **Collections:** `ArrayList`, `HashMap`, `List`, and JavaFX `ObservableList`
- **Input handling and validation:** text fields, password fields, radio buttons, dialogs, and registration checks
- **JavaFX and FXML:** scene changes, lists, tables, tabs, alerts, and a countdown `Timeline`
- **JDBC:** PostgreSQL connections, queries, inserts, and updates
- **Java modules:** `module-info.java` requires JavaFX, `java.sql`, `java.desktop`, and Jakarta Mail
- **Other standard APIs:** `MessageDigest` for hashing, `Collections.shuffle` for question order, and `Desktop.browse` for social links

## Technology

- Java (CI and the original run notes specify JDK 25; JavaFX 25 is the UI toolkit)
- Maven, with the included Maven Wrapper
- JavaFX Controls and FXML
- PostgreSQL JDBC driver
- Jakarta Mail
- GitHub Actions workflow for Maven builds on Ubuntu, Windows, and macOS

## Project structure

```text
.
├── pom.xml
├── mvnw / mvnw.cmd
├── README.md
├── README.txt
├── docs/images/app-window.png
├── src/main/java/
│   ├── module-info.java
│   └── com/example/quizzapplication/
│       ├── Application.java
│       ├── Launcher.java
│       ├── HomeController.java
│       ├── EmailService.java
│       └── miscControllers/
│           ├── QuizHomePageController.java
│           ├── QuizSessionController.java
│           ├── QuizResultsController.java
│           ├── RegisterController.java
│           ├── AdminController.java
│           ├── CreateQuestionController.java
│           └── About / Contact / Credits / Socials controllers
├── src/main/resources/com/example/quizzapplication/
│   ├── *-view.fxml
│   └── PNG's/
└── tests/
    ├── MailTest.java
    └── QuizSearchTest.java
```

`Launcher.main` starts the JavaFX application. Controllers are bound to FXML views. The `tests/` directory is present in the repository; Maven's default test source root is `src/test/java`, and `pom.xml` does not relocate that path.

## Build and run

### Prerequisites

- JDK 25 on `PATH` (`java -version` should report 25)
- Network access for Maven dependency downloads
- Network access to the PostgreSQL database used by login, registration, quizzes, and results

The Maven Wrapper downloads Maven on first use. A separate Maven install is optional.

### Verified commands

These commands were run from the repository root with Temurin JDK 25.

`./mvnw clean compile`, `./mvnw clean verify`, and `./mvnw -DskipTests javafx:run` currently fail on a clean tree because `pom.xml` uses Maven Compiler Plugin 3.1, which does not place the JavaFX and Jakarta Mail modules on the module path.

Compile with a compiler plugin that does use the module path, then launch:

```bash
./mvnw -DskipTests process-resources org.apache.maven.plugins:maven-compiler-plugin:3.13.0:compile
./mvnw -DskipTests javafx:run
```

On Windows:

```bat
mvnw.cmd -DskipTests process-resources org.apache.maven.plugins:maven-compiler-plugin:3.13.0:compile
mvnw.cmd -DskipTests javafx:run
```

The first command copies FXML/resources and compiles the sources. The second command starts the Home window.

`./mvnw -DskipTests package` also fails on a clean tree at the same compile step.

### Using the app

1. Start the application with the commands above.
2. Register or log in. Those actions need the configured PostgreSQL database to be reachable.
3. Students select an active quiz and answer the multiple-choice questions before the timer ends.
4. Admin accounts can open the admin panel to manage quizzes, questions, users, and results.

`README.txt` contains the original packaged-JAR run notes: install Java 25, then launch the JAR with a double-click or `java -jar`.

## Notes

- This is a course-style fundamentals project, not a production service.
- The About and Credits screens list the original team. Credits name Kelsey Martinez among the analysts.
- The screenshot above is a capture of the Home window from a local run of this repository.
