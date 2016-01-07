# Deployment
### Tomcat Deployment
Requirements: 
* MySQL
* maven
* Tomcat

Steps
 1. Create an empty database on MySQL.
 2. Create a "/image" directory on the Root of file system.
 3. Install Tomcat server. REST server will use ROOT.war. If you will ROOT for another project install multiple Tomcat
 4. Install third party jar dependency to local maven repository by running mvn-dependecy/install.sh
 5. Modify the "sculture-rest/src/main/resources/application.properties" file according to your MySQL and Tomcat configurations.
 6. Run "mvn clean install" command on "sculture-rest" directory.
 7. Copy the generated war file on the "sculture-rest/target" to "webapps" directory of Tomcat, and rename it as ROOT.war
 8. Start Tomcat server.
 9. You can access the API by using <your-ip>:<tomcat-port>

### Alternative Deployment
Requirements: 
 * mysql server
 * maven

Steps
 1. Create an empty database on MySQL.
 2. Install third party jar dependency to local maven repository by running mvn-dependecy/install.sh
 3. Modify the "sculture-rest/src/main/resources/application.properties" file according to your MySQL and desired port configurations.
 4. Run "mvn spring-boot:run" on "sculture-rest" directory.
 5. You can access the API by using <your-ip>:<desired-port>