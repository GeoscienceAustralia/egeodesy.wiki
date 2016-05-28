# Nexus repository

An external (to GA) repository is used.  Add this to your `~/.m2/settings.xml`:

    <servers>
        <server>
            <id>nexus.gadevs</id>
            <username>user</username>
            <password>pw</password>
        </server>  
    </servers>
    <mirrors>
        <mirror>
          <id>nexus.gadevs</id>
          <mirrorOf>*</mirrorOf>
          <name>Nexus GA Devs</name>
          <url>https://nexus.gadevs.ga./repository/maven-public/</url>
        </mirror>
    </mirrors>

# Maven settings

These variables are necessary and can be passed on the command-line or set with `MAVEN_OPTS` in (for example) `~/.bash_profile`:

    -Dmaven.wagon.http.ssl.insecure=true -Dmaven.wagon.http.ssl.allowall=true
