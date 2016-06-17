* Documents - http://docs.sonarqube.org/

# Maven Setup

http://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven

Add this to the `pom.xml` (the doco said to your `~/.m2/settings.xml`):

~~~~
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
~~~~

And this to fix it at a version:

~~~~
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.codehaus.mojo</groupId>
                    <artifactId>sonar-maven-plugin</artifactId>
                    <version>2.7.1</version>
                </plugin>
            </plugins>
        </pluginManagement>
~~~~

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

## Java Code Coverage
Using the JaCoCo plugin
* Full list of goals with `mvn help:describe -Dplugin=org.jacoco:jacoco-maven-plugin -Ddetail`
* The maven plugin is as follows - this is being refined so be sure to check out an existing project:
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

# References
* http://www.mojohaus.org/sonar-maven-plugin/
* http://www.eclemma.org/jacoco/trunk/doc/maven.html

