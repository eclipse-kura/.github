# How to contribute to Eclipse Kura

First of all, thanks for considering to contribute to Eclipse Kura. We really appreciate the time and effort you want to
spend helping to improve things around here. And help we can use :-)

Here is a (non-exclusive, non-prioritized) list of things you might be able to help us with:

* bug reports
* bug fixes
* improvements regarding code quality e.g. improving readability, performance, modularity etc.
* documentation (Getting Started guide, Examples, Deployment instructions in cloud environments)
* features (both ideas and code are welcome)
* tests

In order to get you started as fast as possible we need to go through some organizational issues first.

## Legal Requirements

Kura is an [Eclipse IoT](http://iot.eclipse.org) project and as such is governed by the Eclipse Development process.
This process helps us in creating great open source software within a safe legal framework.

### First Steps
For you as a contributor, the following preliminary steps are required in order for us to be able to accept your contribution:

* Sign the [Eclipse Foundation Contributor License Agreement](https://www.eclipse.org/legal/eca/).
In order to do so:

  * Obtain an Eclipse Foundation user ID. Anyone who currently uses Eclipse Bugzilla or Gerrit systems already has one of those.
If you don't already have an account simply [register on the Eclipse web site](https://dev.eclipse.org/site_login/createaccount.php).
  * Once you have your account, log in to the [projects portal](https://projects.eclipse.org/), select *My Account* and then the *Contributor License Agreement* tab.

* Add your GiHub username to your Eclipse Foundation account. Log in to Eclipse and go to [Edit my account](https://dev.eclipse.org/site_login/myaccount.php).

### File Headers
A proper header must be in place for any file contributed to Eclipse Kura. For a new contribution, please add the below header:

```
/*******************************************************************************
 * Copyright (c) <year> <legal entity> and others
 *
 * This program and the accompanying materials are made
 * available under the terms of the Eclipse Public License 2.0
 * which accompanies this distribution, and is available at
 * which is available at https://www.eclipse.org/legal/epl-2.0/
 *
 * SPDX-License-Identifier: EPL-2.0
 * 
 * Contributors:
 *  <legal entity>
 *******************************************************************************/
```

 Please ensure \<year\> is replaced with the current year or range (e.g. 2017 or 2015, 2017).
 Please ensure \<legal entity\> is replaced with the relevant information. If you are editing an existing contribution, feel free
 to create or add your legal entity to the contributors section

### How to Contribute
The easiest way to contribute code/patches/whatever is by creating a GitHub pull request (PR). When you do make sure that you *Sign-off* your commit records using the same email address used for your Eclipse account.

You do this by adding the `-s` flag when you make the commit(s), e.g.

    $> git commit -s -m "feat: shave the yak some more"

You can find all the details in the [Contributing documentation](https://www.eclipse.org/contribute/) document on the Eclipse web site.

#### Development Model

Development on Eclipse Kura™ follows a [variant of the gitflow model](https://github.com/eclipse/kura/wiki/Kura-Git-Workflow).

#### Stale PR policy

To avoid piling up too many Issues and Pull Requests we enabled a Github Action that takes care of automatically closing stale Issues/Pull Request.

- An Issue/Pull Request gets tagged as "_stale_" after **60 days** of inactivity (i.e. no comments/commits etc.)
- An Issue/Pull Request gets automatically closed after being "_stale_" for **14 days** without any update

Keep this in mind when contributing to the Eclipse Kura project.

## Making your Changes

* Fork the repository on GitHub
* Create a new branch for your changes
* Configure your IDE installing:
  * The formatter profile available in kura/setup/formatting/KuraFormatter*.xml
  * The cleanup profile available in kura/setup/formatting/KuraCleanupProfile*.xml
  * [SonarLint](http://www.sonarlint.org/eclipse/index.html)
* Make your changes
* Make sure you include test cases for non-trivial features
* Make sure each new test is annotated as explained in [Test Annotations](#test-annotations)
* Make sure the test suite passes after your changes
* Make sure copyright headers are included in (all) files including updated year(s)
* Make sure build plugins and dependencies and their versions have (approved) CQs
* Make sure proper headers are in place for each file (see above Legal Requirements)
* Commit your changes into that branch
* Use descriptive and meaningful commit messages
* If you have a lot of commits squash them into a single commit
* Make sure you use the `-s` flag when committing as explained above
* Push your changes to your branch in your forked repository
* Make a full clean build (locally and/or using [Travis CI](http://travis-ci.org)) before you submit a pull request

## Tests

Eclipse Kura since 5.1.0 version only accepts tests made following Gherkin format.

Extend the old tests files is still allowed but not creating new ones.

### Gherkin Tests Guidelines

Gherkin is a particular language that originates from Behavioral-Driven Development (BDD). In BDD, the developer defines tests that will guide the development and constitute a requirement. The tests are written by first defining the **feature** that is going to be tested, then defining the most relevant execution paths for that feature, called **scenarios**, and, finally, detailing the scenarios into simple **steps** using Gherkin language.

### Features

Every Gherkin test should test a specific feature. Every tested feature is contained in a single test class.

An example of feature for the H2DbWireStoreComponent can be *“Store wire envelopes“* and the corresponding test class will be StoreWireEnvelopeTest.java.

Guidelines for defining features:

- group features for a specific component in the same test package
- if it is not easy to define a simple name that describes the feature, then maybe it is too complicated and needs to be split into multiple features
- if the tested component is simple, then use the existing naming convention: ComponentNameTest

### Scenarios

Scenarios break down the single feature into steps. Each scenario covers a path of execution for that feature and is identified by a method inside the feature class.

As an example for the H2DbStoreComponent, one can think of a scenario *“Successful store data“* which will correspond to the method successfulStore(), but also of a scenario that should cause an error like *“Store in a DB table that does not exist“*.

Guidelines for defining scenarios:

- try to define also the unhappy paths, i.e. paths that cause errors
- methods that define scenarios do not return values, do not have parameters, and should be annotated with JUnit’s @Test annotation
- the method name should describe the scenario as better as possible; no comments should be needed to understand it; else, break it down into multiple ones
- no nested scenarios
- scenarios should be placed on top of the class, it is the first and only thing that a developer should read to understand the test

### Steps

Steps detail scenarios further. Scenarios contain multiple steps that follow a specific pattern. Steps can be defined using one of these keywords:

***given - when - then***

- **given** defines the test preconditions, an initial context
- **when** defines the actions performed, or events
- **then** describes the effects, the expected outcome

Guidelines for defining steps:

- step methods must be private and separated from the scenarios: public scenarios on top, private steps on the bottom
- steps inside a scenario always follow the *given-when-then* order
- step methods names must start with one of the keywords
- there can be multiple steps of the same kind inside a single scenario, i.e. 3 given, 1 when, 2 then; to improve readability separate them with a blank line to form a group for the *given* steps, one for the *when* steps, and one for the *then* steps
- steps can take arguments
- steps do not return values
- step methods contain asserts

Example of a scenario with steps:

```java
@Test
public void storeOnNotExistentTable() {
  givenDatabaseConnection();
  givenConfigurationWithWrongTableName();
  
  whenWireEnvelopeArrives();

  thenThrowException();
  thenDataNotStored();
}
```

### Internal State and Helpers

Since step and scenario methods are not allowed to return any value, it is sometimes necessary to maintain an **internal state** inside the feature class. Where the tested features require complex dependencies, it might be useful to define an **abstract helper class** which will be inherited by all the feature classes.

The Gherkin reference: https://cucumber.io/docs/gherkin/reference/ 

### Test Annotations

Every new test method must be annotated with the annotations provided by [kura-test-annotations](https://github.com/eclipse-kura/kura-test-annotations). They trace each test to the change it verifies and are shown in the [Allure](https://allurereport.org/) test report.

To add the dependency to a test project, see the [usage instructions](https://github.com/eclipse-kura/kura-test-annotations/blob/develop/README.md#usage). For complete examples, see [EXAMPLES.md](https://github.com/eclipse-kura/kura-test-annotations/blob/develop/EXAMPLES.md).

Example of an annotated scenario:

```java
@Test
@TestIssue("ECESF-987")
@TestLevel(Levels.INTEGRATION)
@TestTechnique({ Techniques.FT, Techniques.EG })
@TestDescription("Verifies that storing a wire envelope fails when the configured table does not exist")
@TestData("Open database connection, configuration with the name of a non-existent table, one wire envelope received")
@TestExpectedResults("An exception is thrown and no data is stored")
public void storeOnNotExistentTable() {
  givenDatabaseConnection();
  givenConfigurationWithWrongTableName();

  whenWireEnvelopeArrives();

  thenThrowException();
  thenDataNotStored();
}
```

Each new test must have all of the following annotations:

| Annotation             | Value                                                                                                                                  |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `@TestIssue`           | The Jira ID(s) of the feature, fix or change under test, e.g. `"ECESF-987"` or `{ "ECESF-987", "ECESF-988" }`                             |
| `@TestLevel`           | `Levels.UNIT` for unit tests, `Levels.INTEGRATION` for integration tests, `Levels.E2E` for end-to-end tests on a target device         |
| `@TestTechnique`       | One or more techniques, e.g. `Techniques.FT` or `{ Techniques.FT, Techniques.EC }`. See [Choosing the technique](#choosing-the-technique) |
| `@TestDescription`     | Human-readable text: what the test verifies                                                                                            |
| `@TestData`            | Human-readable text: the inputs of the test and the procedure                                                                          |
| `@TestExpectedResults` | Human-readable text: the expected results                                                                                              |

`@TestRequirement` replaces `@TestIssue` only when annotating **already existing** tests for which there is no Jira issue. Its value is the ID of the documented requirement(s) the test verifies, e.g. `@TestRequirement({ "DR-CAN-03", "DR-CAN-04" })`. Do not use it for new tests.

In parametrized tests, `@TestData` and `@TestExpectedResults` would be the same for every run. Call `TestSpecification.data(...)` and `TestSpecification.expectedResults(...)` in the test body instead, as shown in the [parametrized test example](https://github.com/eclipse-kura/kura-test-annotations/blob/develop/EXAMPLES.md#example-3-parametrized-test-with-testspecification).

#### Choosing the technique

Pick the techniques by asking **how the test inputs were chosen**. Start from `FT`, then add every other label that applies.

| Label | Technique                                          | Use it when the test...                                                     | Example                                                          | EN 50716:2023       |
|-------|----------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------|---------------------|
| `FT`  | Functional (black-box) test from the specification | checks specified behaviour from the outside, ignoring the implementation    | a valid configuration is applied and the service connects        | Table A.13 (NOTE 2) |
| `EC`  | Equivalence classes and input partition testing    | uses one representative value for each group of inputs treated the same way | port: one valid value, one out of range, one non-numeric         | D.18                |
| `BVA` | Boundary value analysis                            | uses values at, or just beyond, the limits of a range or a size             | port: `0`, `1`, `65535`, `65536`; list: empty, 1 element         | D.4                 |
| `EG`  | Error guessing                                     | tries a case that experience says is likely to break, or checks robustness  | connection dropped while publishing, corrupted file, double stop | D.20                |
| `IT`  | Interface testing                                  | checks the parameters exchanged across an interface between components      | each parameter of a service API at its extremes, others normal   | D.34                |
| `PT`  | Performance testing                                | measures response time, memory or behaviour under load against a target     | 1000 messages are processed in less than 2 s                     | Table A.18          |
| `ES`  | Error seeding                                      | runs against code with **deliberately inserted bugs**, to assess the tests  | mutation testing                                                 | D.21                |

For example, a test that checks that ports `0` and `65536` are rejected is annotated with `@TestTechnique({ Techniques.FT, Techniques.BVA })`.

Commonly confused:

- **`EC` or `BVA`?** A value from the middle of a group is `EC`, a value at its edge is `BVA`. Use both if the test covers both.
- **`EG` or `ES`?** A mock that throws an exception or simulates a failure is `EG`. `ES` requires bugs inserted in the code under test, so it is rarely needed.
- **`IT` or `Levels.INTEGRATION`?** `IT` is about what is tested (the interface), the level is about how much software is assembled. An integration test is not automatically `IT`.

#### Contributors without a Jira ID

The `@TestIssue` annotation is mandatory and its presence is checked by PMD. Since the Jira board is internal to the project maintainers, external contributors can proceed in one of these ways:

- **Ask the maintainers for a Jira ID** in the Pull Request, then use it in the annotation. The maintainers will create the corresponding Jira task, linking the original GitHub issue if there is one.
- **Leave the ID to the maintainers**: they can merge the Pull Request and later create the Jira task and fill in the annotation.

### Manual Tests

Before you submit a Pull Request, ensure that your changes have been tested and are functional in a live environment. If you require additional validation, kindly request your reviewer to perform the necessary tests. It is strongly recommended that you personally verify your changes before submission and only seek further testing when absolutely necessary.

## Submitting the Changes

Submit a pull request via the normal GitHub UI.

We are using the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) convention for our pull request titles. This convention dovetails with [SemVer](https://semver.org/), by describing the features, fixes, and breaking changes made in commit messages.

Every PR which is not in draft mode should follow conventional commit convention for PR title. Therefore the title should be in the format:

```
<type>[optional scope]: <description>
```

Where:
- `<type>` - see [_Type_ section](#type)
- `[optional scope]` - see [_Scope_ section](#scope)
- `<description>` - description of the PR

**BREAKING CHANGE:** a commit that appends a `!` after the type/scope, introduces a breaking API change. A BREAKING CHANGE can be part of commits of any _type_.

Once merged and squashed in the main development branch, the resulting commit message should match the PR title.

For details see the [full specification](https://www.conventionalcommits.org/en/v1.0.0/#specification).

### Type

1.  The type `feat` MUST be used when a commit adds a new feature to your application or library.
2.  The type `fix` MUST be used when a commit represents a bug fix for your application.

Types other than `feat` and `fix` MAY be used in your commit messages and must be one of the following:

- `docs`: Documentation only changes
- `refactor`: A code change that neither fixes a bug nor adds a feature (removing redundant code, code semplification, renaming variables, removing features, etc)
- `test`: Adding missing tests or correcting existing tests
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- `chore`: Tool changes, configuration changes, and changes to things that do not actually go into production at all (upticks/bumps, manual update of release notes...)
- `build`: Changes that affect the build system or external dependencies (dependencies update)
- `ci`: Changes to our CI configuration files and scripts
- `revert`: Reverts a previous commit
- `perf`: A code change that improves performance
- `deprecate`: An API/component deprecation. Use the summary field to provide the API/component which was deprecated (eg: `deprecate: org.eclipse.kura.position.PositionService`)

### Scope

A scope MAY be provided after a type. A scope MUST consist of a noun describing a section of the codebase surrounded by parenthesis, e.g., `fix(parser):`

The scope should describe the section of the code affected by the changes as perceived by the person reading the changelog generated from commit messages.

As a general rule use the last part of the bundle name as the scope (i.e. without `org.eclipse.kura`). If the PR spans across multiple bundles use the main one or do not fill the scope at all.

Example: if a PR adds a feature to the `org.eclipse.kura.core.keystore` bundle, the PR title shoud be `feat(core.keystore): new awesome feature`.

## After Submitting

* Do not use your branch for any other development, otherwise further changes that you make will be visible in the PR.
