In order to use this library with Java you will need Maven.
Once it's done you have to write next lines to your ```pom.xml```:
```
    <repositories>
        <repository>
            <id>JavaAES</id>
            <url>https://github.com/gigel773/fastEncryption/raw/JavaMavenRelease</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>fastEncryption</groupId>
            <artifactId>AesJavaWrapper</artifactId>
            <version>[PLACE FOR LATEST VERSION]</version>
        </dependency>
    </dependencies>
```
As you can see in this lines there are NO version specified. You can get information about latest release version from the main page of the project.

All functionality is placed in package ```com.nntu.*```