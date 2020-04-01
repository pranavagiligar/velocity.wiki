1. Install free [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/#section=mac) and opt for Kotlin in it 
2. [Clone](https://github.com/pranavagiligar/demospring.git) this repository
3. Setup MongoDB server. Easy one is to get free MongoDB database in a hosted server from [HERE](https://account.mongodb.com/account/login)
   - Get setup of cloud MongoDB(Atlas) [HERE](docs/CLOUD_MONGODB_SETUP.md)   
4. Building the project
    1. For Windows: Open the Command prompt in the project directory
        * run the command `gradlew.bat clean bootRun`
    2. For Linux or Mac: Open the Terminal emulator in the project directory
        * run command `./gradlew clean bootRun`
        
             Note: In case you just want to generate JAR file, replace `bootRun` with `bootJar` or `build`
        
    3. Running the jar can be done using command `java -jar -Ddebug=true build/libs/velocity_{version}_{yyMMddHHmm}/server-{version}.jar`
       - example: 

        ```
        pranava@ubuntu:~/velocity$ pwd
        /home/pranava/velocity
        
        pranava@ubuntu:~/velocity$ ./gradlew clean build
        > Task :compileKotlin
        BUILD SUCCESSFUL in 3s
        5 actionable tasks: 5 executed
        
        pranava@ubuntu:~/velocity$ java -jar -Ddebug=true build/libs/velocity_0.0.1-SNAPSHOT_2003102238/server-0.0.1-SNAPSHOT.jar
          Spring Boot         (v2.2.4.RELEASE)
      
        embedded.tomcat.TomcatWebServer    : Tomcat started on port: 80 (http) with context path '/api'
        com.velocity.VelocityApplicationKt : Started VelocityApplicationKt in 4.256 seconds
       ```
       
       If you are seeing _Tomcat Started_ and _Started VelocityApplicationKt_, means project successfully built and running on _**port 80**_
       Note: `-Ddebug=true` switch is temporary. Future commits would include Custom Run configuration file. 
  
 5. Insert roles into `roles` collection in MongoDB.
 
    ```
    db.roles.insertMany([
       { name: "ROLE_USER" },
       { name: "ROLE_MODERATOR" },
       { name: "ROLE_ADMIN" },
    ])
    ```
    Note: Currently this is manual step. In future this might be done through an API 
   
 6. Running the project: Open a web browser and open `http://localhost/api/server/info` which will show a welcome page
 
    ##### Note: This Project needs Java 8/11
 