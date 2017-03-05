# Development Instructions

## You may require following tools to be configured and running on your system
* MongoDB database instance (version 3.4)
* JDK 1.8 +
* Node.js and bower
* Webserver(Tested on Tomcat 8.0)

## Build instructions
1. Check out the project from github
2. Go to src\main\webapp\resources\theme1 folder and execute `bower install` in terminal to install ui libraries
3. DB connectivity and User informations can be found on <br>
`src\main\webapp\WEB-INF\mvc-dispatcher-servlet.xml`<br>
`src\main\webapp\WEB-INF\spring-security.xml`
Change if it is necessary

4. Go back again to the Project root folder. run  `mvn install` to build the project
