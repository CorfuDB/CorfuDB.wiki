One of the first things you might want to do is use CorfuDB as a package from another package. To do this, in another package, you need to edit the maven pom file and add the follows:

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

