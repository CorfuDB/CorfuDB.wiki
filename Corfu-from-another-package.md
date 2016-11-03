One of the first things you might want to do is use CorfuDB as a package from another package. Luckily, the CorfuDB github repo serves as maven package repo on CorfuDB. To refer to the Corfu jar, add the following to pom.xml in your other package:

        <repositories>
        <repository>
            <id>corfu-mvn-repo</id>
            <url>https://raw.github.com/CorfuDB/CorfuDB/mvn-repo/</url>
            <snapshots>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
            </snapshots>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>org.corfudb</groupId>
            <artifactId>corfu</artifactId>
            <version>LATEST</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>

Note: You might need to make sure that your IDE (Eclipse/IntelliJ) (re-)imports maven packages, in order for it to discover the CorfuDB dependency.

For an example application using CorfuDB as a remote package, see [CorfuDB-HelloWorld package](https://github.com/CorfuDB/CorfuDB-HelloWorld)