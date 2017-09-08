# Quickstart 

By default, sprout-spring-boot-starter maps the root ["/"] url to the SPA controller. This starter can be added to an existing spring-boot app, but keep this in mind when configuring your MVC routing.  

We will start with a new Spring Boot app created with the initializr - [https://start.spring.io/](https://start.spring.io/)

I've added 3 dependencies - Web, Thymeleaf, and Security -   

![Initializr](https://github.com/savantly-net/sprout-spring-boot-starter/blob/master/src/test/resources/images/initializr.png?raw=true)


Download the spring-boot project and open it in your preferred editor -  


Add the *sprout-spring-boot-starter* dependency to the pom.xml  
Be sure to use the latest version - This wiki page may not be up to date.  

    <dependency>
        <groupId>net.savantly.sprout</groupId>
        <artifactId>sprout-spring-boot-starter</artifactId>
        <version>0.0.1-RELEASE</version>
    </dependency>


Run your spring-boot app, and access the site in the browser - http://localhost:8080/   

`mvn spring-boot:run`



You may be prompted for a username and password. The username is "user" and the password is available in the console output.  


