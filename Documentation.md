# Note
This API is not recommended for public use, yet.

# Download
The API can be downloaded [here](https://github.com/Preponderous-Software/Ponder/releases).

# Adding the JAR to a Maven project in IntelliJ
1) Copy the JAR into a folder in your project.
2) Add this to your pom.xml in the dependencies section:
>
    <dependency>
      <groupId>dansplugins</groupId>
      <artifactId>Ponder</artifactId>
      <version>(version)</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/(path-to-JAR)/Ponder-(version).jar</systemPath>
    </dependency>

![](https://i.imgur.com/9VFIWRH.png)

3) Add the JAR as a module in File --> Project Structure --> Modules.

![](https://i.imgur.com/VJL9qcZ.png)

# Projects Using the External API
1) [Languages](https://github.com/Preponderous-Software/Languages)

# Integrator Class
When using this API, I have preferred to use an integrator class to check if the API is available and to get the API itself. Such an integrator is included with the API.