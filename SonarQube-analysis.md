* Documents - http://docs.sonarqube.org/

# Maven Setup

http://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven

Add this to the `pom.xml` (the doco said to your `~/.m2/settings.xml`):

       <profile>
            <id>sonar</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <sonar.host.url>https://sonar.gadevs.ga/</sonar.host.url>
                <sonar.projectKey>ga.hellfish:hydroid</sonar.projectKey>
                <sonar.projectName>${project.artifactId}</sonar.projectName>
                <sonar.projectVersion>${project.version}</sonar.projectVersion>
                <sonar.language>java</sonar.language>
                <sonar.sources>src/main</sonar.sources>
                <sonar.test>src/test</sonar.test>
                <sonar.scm.provider>git</sonar.scm.provider>
                <sonar.exclusions></sonar.exclusions>
                <sonar.language>java</sonar.language>
                <sonar.login>__USER__</sonar.login>
                <sonar.password>__PW__</sonar.password>
                <sonar.dynamicAnalysis>reuseReports</sonar.dynamicAnalysis>
                <!--<sonar.java.coveragePlugin>jacoco</sonar.java.coveragePlugin>-->
                <!--<sonar.jacoco.reportPath>${basedir}/target/coverage-reports/jacoco-unit.exec</sonar.jacoco.reportPath>-->
            </properties>
        </profile>

And this to fix it at a version:

        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.sonarsource.scanner.maven</groupId>
                    <artifactId>sonar-maven-plugin</artifactId>
                    <version>3.0.1</version>
                </plugin>
            </plugins>
        </pluginManagement>
