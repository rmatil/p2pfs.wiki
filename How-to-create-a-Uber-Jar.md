# How to create an Uber JAR with all project dependencies

### Maven assembly plugin
Make sure the following exists in your `pom.xml`: 

```

    <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-assembly-plugin</artifactId>
    <configuration>
    <archive>
    <manifest>
    <mainClass>my.package.to.my.MainClass</mainClass>
    </manifest>
    </archive>
    </configuration>
   </plugin>

```

### Download and install Maven for the Command Line

If you do not already have installed maven for the cli (`mvn` should be available as cli command):
If you are on OS X and have `brew` already installed, type `brew install maven`.
If not, you might find maven [here](https://maven.apache.org/download.cgi)

### Build JAR
Once you installed mvn for the command line do the following:

* On the command line navigate to the root directory of this project, i.e. the directory where `pom.xml` is located.
* Type `mvn assembly:assembly -DdescriptorId=jar-with-dependencies` and hit enter
* The builded jar will be located in `target/`
