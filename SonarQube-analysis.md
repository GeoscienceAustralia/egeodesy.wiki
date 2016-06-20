* Documents - http://docs.sonarqube.org/
* Run out with - `mvn clean test sonar:sonar` # or after any goal that runs test

# Maven Setup

http://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven

Add this to the `pom.xml`.  Some notes:
* Note the use of a login token.  Individual users generate these tokens and currently one of mine is being used.  After I leave (and lose my Sonar account) a new one will need to be generated
* `jacoco-maven-plugin` is a separate plugin used for code coverage.  The report it generates is defined as a property.  Further customisation of this plugin may be required (see below).

~~~~
       <profile>
            <id>sonar</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <sonar.host.url>https://sonar.gadevs.ga/</sonar.host.url>
                <sonar.projectKey>geodesy</sonar.projectKey>
                <sonar.projectName>${project.artifactId}</sonar.projectName>
                <sonar.projectVersion>${project.version}</sonar.projectVersion>
                <sonar.language>java</sonar.language>
                <sonar.sources>src/main</sonar.sources>
                <sonar.test>target/test-classes</sonar.test>
                <sonar.scm.provider>git</sonar.scm.provider>
                <sonar.exclusions></sonar.exclusions>
                <sonar.login>__LOGIN_TOKEN_FROM_ANY_VALID_USER__</sonar.login>
                <sonar.dynamicAnalysis>reuseReports</sonar.dynamicAnalysis>
                <sonar.java.coveragePlugin>jacoco</sonar.java.coveragePlugin>
                <sonar.jacoco.reportPath>${basedir}/target/coverage-reports/jacoco-unit.exec</sonar.jacoco.reportPath>
            </properties>
        </profile>
~~~~

And the plugin:

~~~~
            <plugins>
                <plugin>
                    <groupId>org.codehaus.mojo</groupId>
                    <artifactId>sonar-maven-plugin</artifactId>
                    <version>2.7.1</version>
                </plugin>
            </plugins>
~~~~

## Java Code Coverage
Using the JaCoCo plugin
* Full list of goals with `mvn help:describe -Dplugin=org.jacoco:jacoco-maven-plugin -Ddetail`
* The maven plugin definition is as follows - this is being refined so be sure to check out an existing project:
~~~~~
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.7.8-SNAPSHOT</version>
                <executions>
                    <execution>
                        <id>default-prepare-agent</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>default-prepare-agent-integration</id>
                        <goals>
                            <goal>prepare-agent-integration</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>default-report</id>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>default-report-integration</id>
                        <goals>
                            <goal>report-integration</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>default-check</id>
                        <goals>
                            <goal>check</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <!--  implementation is needed only for Maven 2  -->
                                <rule implementation="org.jacoco.maven.RuleConfiguration">
                                    <element>BUNDLE</element>
                                    <limits>
                                        <!--  implementation is needed only for Maven 2  -->
                                        <limit implementation="org.jacoco.report.check.Limit">
                                            <counter>COMPLEXITY</counter>
                                            <value>COVEREDRATIO</value>
                                            <minimum>0.60</minimum>
                                        </limit>
                                    </limits>
                                </rule>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
~~~~

We will need to customise the rules.  See http://docs.sonarqube.org/display/SONAR/Analysis+Parameters.

## SSL (HTTPS) 

Communication is over SSL (HTTPS) so a certificate needs to be setup on the development machines:

 1.    Go to https://sonar.gadevs.ga and download the certificate.  Click the lock icon, do whatever to find the place and download the certificate somewhere.  See http://superuser.com/a/97203/233811.
 1.    On the command-line (for *Nix / MacOSX - something similar for Windows) do this:
~~~~
    # Assuming you don't already have a keystore or none with the name `~/.trust.jks`
    keytool -v -alias SonarServer -import \
    -file _Sonar Server Cert_ \
    -keystore /home/users/_user_/trust.jks
    # Enter password - eg. changeit
~~~~
 1.    Now the truststore needs to be used in the maven call.  Add this to your `~/.bash_profile`
~~~~
    MAVEN_OPTS=-Dmaven.wagon.http.ssl.insecure=true \
    -Dmaven.wagon.http.ssl.allowall=true \
    -Djavax.net.ssl.trustStore=/home/users/_user_/.trust.jks \
    -Djavax.net.ssl.trustStorePassword=changeit"
~~~~

## References
* http://www.mojohaus.org/sonar-maven-plugin/
* http://www.eclemma.org/jacoco/trunk/doc/maven.html
* http://docs.sonarqube.org/display/SONAR/Analysis+Parameters 

# Configuration

## Adding Rules
1. A large number of rules are defined and it is unlikely we would add any more.  See `Rules` tab up the very top.
2. However, the rule may not be in the current Quality Profile.  You can see the active Quality Profile by selecting a project and on the right hand side the Quality Profile is displayed.  Clicking on this will show how many active rules there are
3. If the rule you desire is not in the Quality Profile then find it under the Rules Tab (you can narrow the search on the left hand side, however I can't find a way to show rules that AREN'T in the profile).
33. Select the Rule and down the bottom it will list the Quality Profiles it is in.  If it isn't in the one we are using (*Sonar Default*) then click `Activate` and add to it.

## Isolating Issues 
1. Choose a project, go to the Issues page using the Issues tab up the top
2. Narrow focus using selection boxes down the side along with selecting a specific item.  For example `Rule > Public types, methods and fields (API) should be documented`

# Clients

This is a good way to run analysis before pushing to the server to be merged with Master.

* Intellij, Eclipse and Visual Studio - http://www.sonarlint.org/intellij/
* Install the plugin
* Generate your own token through your https://sonar.gadevs.ga/ login
* You can run Sonar analysis on the current file or all files you have open