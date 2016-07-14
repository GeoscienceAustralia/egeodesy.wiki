There are the following tests for domain-model and web-services (the others have unit tests only):
1. Unit (default)
2. Integration (no Sonar analysis)
3. Functional (no Sonar analysis)
4. Sonar Analysis (runs its own Integration and Functional tests)

All tests can be prevented by using the `skipTests` argument:

    mvn clean install -DskipTests

# Unit tests
These are run during the build process so can be achieved by invoking any Maven phase:

    mvn test
    mvn install
    mvn package

To runs specific tests use the test argument:

    mvn test -Dtest=SomeTest

# Integration (no Sonar analysis)

These are run under the `integration-test` profile.

    mvn clean verify -Pintegration-test

To runs specific tests use the it.test argument:

    mvn verify -Dit.test=SomeTest

# Functional (no Sonar analysis)

These are run under the `system-test` profile.

    mvn clean verify -Psystem-test

To runs specific tests use the it.test argument:

    mvn verify -Dit.test=SomeTest

# Sonar Analysis

This runs its own Integration and Functional tests - necessary as instrumenting the code is required for the analysis and it has been shown to consume an extra 25% time.

These are run under the `sonar` profile.

    mvn clean verify -Psonar
   
And will send static analysis and coverage data to Sonar.  See [SonarQube-analysis](/GeoscienceAustralia/eGeodesy/wiki/SonarQube-analysis).