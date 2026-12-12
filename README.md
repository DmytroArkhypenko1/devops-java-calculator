# Java Calculator - DevOps Project

## Contact

- **Maintainer:** [DmytroArkhypenko1](https://github.com/DmytroArkhypenko1)
- **Email:** L00194711@atu.ie
- **Availability:** Mon-Fri 10am-9pm (GMT+0)

Use GitHub Issues for project tasks, ordinary bug reports and feature requests. Use email for direct enquiries or information that should not be posted publicly.

## Overview

A Spring Boot web calculator supporting addition, subtraction, multiplication and division.

This project demonstrates GitHub project planning, feature branches, pull requests, automated testing and continuous integration.

**Current status: version 1.0.0 released.**

## Features

- Four arithmetic operations with whole and decimal numbers.
- A web interface built with Thymeleaf.
- Server-side validation of missing, invalid and non-finite input.
- Division-by-zero and arithmetic overflow messages.
- Preservation of submitted values and the selected operation.
- Unit tests, HTTP validation tests and an explicit JUnit test suite.
- Automated build and test execution through GitHub Actions.


## Technology

- Java 21
- Spring Boot 3.5.6
- Maven
- Spring MVC
- Thymeleaf
- JUnit Jupiter and JUnit Platform Suite
- Spring MockMvc
- GitHub Actions

## Prerequisites

Install JDK 21, Maven and Git.

Verify the installation:

```shell
java -version
javac -version
mvn -version
git --version
```

Both Java and Maven should use JDK 21. Set `JAVA_HOME` to the JDK installation if Maven uses a different Java version.

## Get the project

```shell
git clone https://github.com/DmytroArkhypenko1/devops-java-calculator devops-java-calculator
cd devops-java-calculator
```

`dev` contains integrated development work. `main` receives reviewed releases through a separate release pull request.

## Build

From the directory containing `pom.xml`, run:

```shell
mvn clean verify
```

This cleans previous build output, compiles the application, runs tests and packages an executable Spring Boot JAR.

Generated files are stored in `target/`, which is excluded from Git.

## Run

```shell
mvn spring-boot:run
```

Open [http://localhost:8080](http://localhost:8080).

Alternatively, after building:

```shell
java -jar target/calculator-0.0.1-SNAPSHOT.jar
```

Stop the application with `Ctrl+C`.

## Use the calculator

Enter two numbers, select an operation and click **Calculate**.

| First number | Operation | Second number | Result |
|---|---|---|---|
| 8 | Addition | 2 | 10 |
| 8 | Subtraction | 2 | 6 |
| 8 | Multiplication | 2 | 16 |
| 5 | Division | 2 | 2.5 |
| -3 | Addition | 3 | 0 |
| 2.5 | Multiplication | 1.2 | 3 |

Use a dot as the decimal separator. Scientific notation is supported, for example `1e308`.

The endpoints are:

- `GET /`: display the calculator.
- `POST /`: process form parameters `a`, `b` and `operation`.

Supported operation values are `add`, `subtract`, `multiply` and `divide`.

## Validation and numerical limitations

| Condition | Message |
|---|---|
| Missing or blank operand | Enter both numbers. |
| Non-numeric or non-finite operand | Enter valid finite numbers. |
| Missing or unsupported operation | Select a valid operation. |
| Division by positive or negative zero | Cannot divide by zero. |
| Non-finite calculation result | The result is outside the supported range. |

Validation takes place on the server. Browser-required fields also help prevent empty submissions.

The calculator uses Java `double` arithmetic. Some decimal values cannot be represented exactly, so small rounding differences are expected. This is a learning calculator and is not intended for financial calculations requiring exact decimal arithmetic.

For example, `1e308 + 1e308` exceeds the finite `double` range and displays the result-range error.

Arithmetic methods retain Java floating-point behavior. The web controller detects non-finite results and converts them into user-friendly messages.

## Automated tests

Run the standard tests:

```shell
mvn test
```

Run one test class:

```shell
mvn test "-Dtest=CalculatorTest"
```

Run the explicit suite:

```shell
mvn test "-Dtest=CalculatorTestSuite"
```

Run the complete build verification:

```shell
mvn clean verify
```

| Test class | Responsibility |
|---|---|
| `CalculatorTest` | Arithmetic operations, decimal comparisons, overflow behavior and zero-divisor exceptions |
| `CalculatorControllerTest` | Operation selection, view names and model attributes |
| `CalculatorValidationTest` | HTTP validation, rendered errors, escaped input and recovery after errors |
| `CalculatorTestSuite` | Explicit selection of the three test classes above |

Decimal arithmetic assertions use a tolerance of `0.000000001`.

Surefire does not discover the filename `CalculatorTestSuite` through its default test naming patterns, so the suite is run explicitly. The standard run and suite run execute the same tests; they do not represent two separate sets of unique tests.

Maven is configured to fail when no tests are executed.

Reports are available in `target/surefire-reports/`. Later test runs may overwrite earlier reports.

## Continuous integration

Workflow file: [`.github/workflows/maven-test-1.yml`](.github/workflows/maven-test-1.yml).

The **Calculator CI** workflow contains the **test-and-build** job and runs on:

- Pull requests targeting `dev` or `main`.
- Pushes to `dev` or `main`.
- Manual dispatch, once the workflow is available on the default branch.

The job:

1. Checks out the repository.
2. Configures Temurin Java 21 and Maven dependency caching.
3. Runs `mvn --batch-mode --no-transfer-progress clean verify`.
4. Runs `CalculatorTestSuite` explicitly.

The workflow uses read-only repository permissions and a 15-minute job timeout. A failed build or test fails the job.

Open **Actions -> Calculator CI -> a run -> test-and-build** to inspect its output.

CI failure detection was demonstrated by temporarily changing an expected test result on the feature branch, observing a failed run, restoring the assertion and confirming a successful run before merging.

### Justification

GitHub Actions was chosen to implement continuous integration due to its built-in integration with GitHub repositories and pull requests.

The pipeline is triggered by pull requests and changes pushed to the dev or main repositories, and can also be run manually.

The pipeline performs repository ckeckout, sets up the Java 21 environment, runs a Maven build check, executes automated tests, and explicitly runs a set of JUnit tests.

Running the pipeline before integration helps to identify defects at an early stage by flagging failed test runs.

## Branching strategy

| Branch | Purpose |
|---|---|
| `main` | Default branch for stable releases |
| `dev` | Integration of completed development work |
| `feature/*` | Work on an individual Issue |

The development flow is:

```text
feature branches -> dev -> main
```

For each implementation task:

1. Select the Issue and move it from **Todo** to **In Progress**.
2. Update the local `dev` branch.
3. Create the Issue's feature branch from `dev`.
4. Implement the change and run the relevant tests.
5. Commit with the Issue number and push the feature branch.
6. Open a pull request targeting `dev` and reference the Issue.
7. Review the diff and validation results. Once CI is configured, confirm the latest checks pass.
8. Merge the PR into `dev` using **Create a merge commit**.
9. Verify the integrated work and move the Issue to **Ready for release**.

New tasks start from the latest `dev`:

```shell
git switch dev
git pull --ff-only origin dev
git switch -c feature/example-task
```

Сhanges are submitted through PRs rather than direct development pushes to `dev` or `main`.

A release PR merges `dev` into `main` using **Create a merge commit**, preserving the original commits and their Issue references.

### Justification

The reason for chosing this branching strategy is to isolate development and stable releases. Feature branches allows independent development and testing for each change and feature, without affecting stability of the main branch.

Development branch provides and intermediate integration stage, where we can check and combine all completed features before release.

Pull Requests were used to give an ability to review changes in the code, understand implementation details, link relevant issues and check test results before merging.

## Commit messages and Issue references

Every development commit must reference its related Issue.

Use `Refs` while work is ongoing:

```text
feat: add multiplication method (Refs #4)
```

Use `Closes` when the implementation and its required verification are complete:

```text
feat: complete multiplication with tests (Closes #4)
```

The number above is an example. Use the actual GitHub Issue number.

With `main` as the default branch, a closing commit does not close an Issue while it is only on a feature branch or `dev`. GitHub closes the Issue when that commit reaches `main`.

PR descriptions must also include the related Issue, a summary of the changes and actual validation results.

The release Issue uses `Refs` and remains open until post-merge checks, tagging and publication are complete.

### Justification

For commit naming i used Conventional Commits inspired style, to maintain consistent and understandable commit history.

I used prefixes like 'feat', 'fix', 'test', 'docs' and 'ci' to describe purpose of incoming changes.

Also issue references were included in commits using this sctructure:

```text
feat: add multiplication method (Refs #4)
feat: complete multiplication with tests (Closes #4)
```

Refs keyowrd was used to show connection between the commit and the Issue. Closes tells that task is done and also gives ability to cloase Issue automatically by merging the commit into default branch (main).

## Project planning

[Open the GitHub Project board](https://github.com/users/DmytroArkhypenko1/projects/2).

The initial backlog is organised into ten Issues covering project setup, arithmetic operations, the controller, the interface, validation, the test suite and CI, documentation, and release.

Each Issue includes a description, tasks, acceptance criteria, Definition of Ready and Definition of Done, together with an assignee, labels, milestone and sprint.

| Milestone | Scope |
|---|---|
| M1 - Calculator operations | Project setup and four arithmetic operations |
| M2 - Working web calculator | Controller, interface and validation |
| M3 - Tested and documented release | Test suite, CI, documentation and release |

- **Sprint 1:** Project setup and operations.
- **Sprint 2:** Web interface and release.
- **Statuses:** Todo -> In Progress -> Ready for release -> Done.

Issues are moved to **Ready for release** after their verified changes are merged into `dev`. The Project's **Item closed** workflow should be configured to move closed Issues to **Done**.

### Justification

GitHub issues were used to describe and track development tasks. Each issue represents a specific piece of work and contains relevant planning information:

- Description of task, requirements for its emplementation.
- Acceptance criteria.
- DoR (Definition of Ready).
- DoR (Definition of Done).
- Dependencies, priority, effort estimation.
- Related branch, milestone, labels and sprint.

This approach helps define clear requirements before starting development and set measurable conditions for determining whether a task completed successfully.

Also Issues can be linked to commits and Pull Requests. This allows to track connection between project requirements, implementation and verification. 

For visualising development progress and centralised task management I choose to use Kanban like GitHub Project Board with pattern 'Todo' - 'In Progress' - 'Ready for release' - 'Done'.

'Ready for release' column was added to move completed issues to it after megring changes to dev branch. Moving issue to column 'Done' happens automatically after closing issue by merging all changes to default branch using 'Closes #number' keyword.

Project was split in three Milestones mentioned above. This structure follows logical dependencies between project components. First calculation core logic was built, then after the web interface and in the end final validation and release.

Sprints were used to split development into manageable periods with short term objectives and organise development into iterations.

## Repository structure

```text
.github/
└── workflows/
    └── maven-test-1.yml
src/
├── main/
│   ├── java/com/example/calculator/
│   │   ├── CalculatorApplication.java
│   │   ├── Calculator.java
│   │   └── CalculatorController.java
│   └── resources/templates/
│       └── index.html
└── test/java/com/example/calculator/
    ├── CalculatorTest.java
    ├── CalculatorControllerTest.java
    ├── CalculatorValidationTest.java
    └── CalculatorTestSuite.java
.gitignore
pom.xml
README.md
SECURITY.md
```

## Release Management

Before publishing, the integrated application will be checked through automated tests and browser verification. The release PR will merge `dev` into `main`, followed by verification of CI on `main`, creation of the release tag and publication of release notes.

### Justification

First stable version of a calculator was released with tag v1.0.0. This follows MAJOR.MINOR.PATCH versioning format. 

This version was selected beacuse it represents first stable version of the calculator with intended functionality.

Tags gives a permanent reference to a specific version of source code. This improves reproducibility and gives an ability to retrieve any previous release version independently of ongoing development.

## Troubleshooting

- **Java version mismatch:** check `mvn -version` and ensure `JAVA_HOME` points to JDK 21.
- **Port 8080 is occupied:** stop the other application or run the packaged JAR with `--server.port=8081`.
- **Suite API compilation error:** confirm that the `junit-platform-suite` test dependency is present and reload the Maven project.
- **No tests executed:** check the class or method name. Select `CalculatorTestSuite` explicitly when running the suite.
- **Old page content:** save the source template, stop the application, run `mvn clean verify` and restart it.

## Security

See [SECURITY.md](SECURITY.md) for supported versions and vulnerability reporting instructions.
