<p align="center"><img src="docs/assets/istqb-hello-world-banner.svg" width="100%" alt="istqb-hello-world: a lilac dumbbell in the shape of the letter H. Dead weight until you lift it."></p>

# Testing "Hello, World!" with ISTQB CTFL & TestNG (Imperative Edition)

[![CI](https://github.com/topchiyski/istqb-hello-world/actions/workflows/ci.yml/badge.svg)](https://github.com/topchiyski/istqb-hello-world/actions/workflows/ci.yml)

**Six ISTQB CTFL test techniques applied to a Java "Hello, World!" with TestNG.**

> Every developer writes `"Hello, World!"` on day one. Almost no one learns how to test it on day two.

This is the code behind my LinkedIn article [ISTQB Is Dead Weight Until You Code It](https://www.linkedin.com/pulse/istqb-dead-weight-until-you-code-stoyan-topchiyski-irtpf).

This repository shows how the core test design techniques of the **ISTQB Certified Tester Foundation Level (CTFL v4.0)** syllabus apply to a beginner-friendly `"Hello, World!"` program in **Java** using **TestNG**.

The code is written in **100% classic imperative style**: no lambdas, no functional interfaces, and explicit `if/else` control flow. That way the focus stays on the testing techniques, not on language features.

Tag [`v1.0.0`](https://github.com/topchiyski/istqb-hello-world/tree/v1.0.0) is the version that was current when the article was published. The article was updated since; `main` also has small fixes made later.

## Start here

- **JDK 25**, the latest long-term support (LTS) release, not just a JRE. This project is built and tested on JDK 25 only and moves on with the next LTS release. Check with `java -version` and make sure `JAVA_HOME` points to it.

That's it. You do **not** need to install Maven. The project ships with the [Maven Wrapper](https://maven.apache.org/tools/wrapper/), which downloads the correct Maven version automatically on first run.

macOS / Linux:

```bash
./mvnw clean verify
```

Windows (Command Prompt):

```bat
mvnw.cmd clean verify
```

Windows (PowerShell):

```powershell
.\mvnw.cmd clean verify
```

Expected result: `Tests run: 13, Failures: 0, Errors: 0, Skipped: 0`, `All coverage checks have been met.` and `BUILD SUCCESS`.

`verify` runs the tests and then the coverage gate. To run only the tests, use `clean test` instead.

> Already have Maven installed? `mvn clean verify` works too.

## What's inside

```text
.
├── .github/                         # CI workflow and Dependabot configuration
├── .mvn/wrapper/                    # Maven Wrapper config (pins the Maven version)
├── mvnw                             # Maven Wrapper script (macOS / Linux)
├── mvnw.cmd                         # Maven Wrapper script (Windows)
├── pom.xml
└── src
    ├── main/java/com/topchiyski/helloworld
    │   └── HelloWorld.java          # System under test
    └── test/java/com/topchiyski/helloworld
        └── HelloWorldTest.java      # ISTQB technique-driven tests
```

### Business rules under test

Defined in [`HelloWorld.java`](src/main/java/com/topchiyski/helloworld/HelloWorld.java):

| # | Rule | Behavior |
| :--- | :--- | :--- |
| 1 | **Default** | If `name` is `null` or blank, greet `"World"`. |
| 2 | **Length** | A custom name must be **1 to 20 characters** long (after trimming leading/trailing spaces). |
| 3 | **Style** | `isFormal = true` uses `"Good day"` instead of `"Hello"`.<br>`isShouting = true` converts the greeting to `UPPERCASE` and ends with `"!"` instead of `"."`. |
| 4 | **State** | The greeter can be turned `ON` or `OFF`. Calling `greet()` while `OFF` throws an `IllegalStateException`. |

### ISTQB traceability matrix

Each test in [`HelloWorldTest.java`](src/test/java/com/topchiyski/helloworld/HelloWorldTest.java) maps to a CTFL technique. The syllabus also covers exploratory testing, checklist-based testing and collaboration-based approaches; those happen with people rather than in a unit test, so they are not coded here.

| ISTQB Category | Technique | Test Method(s) | What It Verifies |
| :--- | :--- | :--- | :--- |
| **Black-Box** | Equivalence Partitioning (EP) | `testValidEquivalencePartitions()`<br>`testInvalidEquivalencePartition()` | Valid partitions (`null`, blank, normal name) and the invalid partition (>20 chars) |
| **Black-Box** | Boundary Value Analysis (BVA) | `testValidBoundaryValues()`<br>`testInvalidUpperBoundaryValue()` | Exact edges of the length limit (`0`, `1`, `19`, `20`, and `21` characters) |
| **Black-Box** | Decision Table Testing | `testDecisionTableRules()` | All 4 combinations of `isFormal` and `isShouting` via TestNG `@DataProvider` |
| **Black-Box** | State Transition Testing | `testStateTransitions()`<br>`testStateSelfTransitions()` | Every valid transition (`ON -> OFF`, `OFF -> ON`, `ON -> ON`, `OFF -> OFF`) and blocked actions in the `OFF` state |
| **White-Box** | Statement & Branch Coverage | `testFullBranchAndStatementCoverage()` | Every statement and `if/else` branch in `greetWithStyle()`; [JaCoCo](https://www.jacoco.org/jacoco/) measures 100% line and branch coverage of `HelloWorld` for the whole suite and fails the build below it |
| **Experience-Based** | Error Guessing | `testErrorGuessingWhitespaceAndPadding()`<br>`testErrorGuessingShoutingOnTurkishComputer()` | Padded whitespace (`"   Alice   "`), trimming before length validation, and the same capitals on a computer set to Turkish |

## How it is tested

Every push to `main` and every pull request runs the tests and the coverage gate on Linux and Windows, with JDK 25. The build fails below 100% line and branch coverage of `HelloWorld`.

After `verify`, open `target/site/jacoco/index.html` to see line and branch coverage of `HelloWorld`, line by line.

The Maven Surefire plugin finds and runs the TestNG tests automatically (on the JUnit Platform since Surefire 3.6), so no `testng.xml` suite file is needed.

## About the author

I'm **Stoyan Topchiyski**, a test automation engineer and the creator of [**Kalinka**](https://github.com/topchiyski/kalinka), a free, open source place to learn testing.

Questions, ideas, or something I got wrong? Write to me on [LinkedIn](https://www.linkedin.com/in/stoyan-topchiyski/). All my work and all my accounts are on [my GitHub page](https://github.com/topchiyski).

**More of my repositories**

<p>
  <a href="https://github.com/topchiyski/playwright-maistor"><img src="https://raw.githubusercontent.com/topchiyski/playwright-maistor/main/docs/assets/maistor-banner.svg" width="32%" alt="playwright maistor"></a>
  <a href="https://github.com/topchiyski/java-httpclient"><img src="https://raw.githubusercontent.com/topchiyski/java-httpclient/main/docs/assets/java-httpclient-banner.svg" width="32%" alt="built-in httpclient"></a>
  <a href="https://github.com/topchiyski/var-good-bad-ugly"><img src="https://raw.githubusercontent.com/topchiyski/var-good-bad-ugly/main/docs/assets/var-good-bad-ugly-banner.svg" width="32%" alt="var: good, bad, ugly"></a>
</p>

## License

This project is licensed under the [MIT License](LICENSE).
