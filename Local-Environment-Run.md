## System Tools
* Java 1.8
* MySQL 5.7
* Spring Boot 2.0.6
* Maven 3.6.0

## Steps to run project locally

#### Environment preparation
* Need to install `Java`, `Maven` and `Mysql` in your machine.
* Collect `settings.xml` file from project member and put the file in the `./m2` folder.
* Download the project using git command `git clone git@github.com:monstar-lab-bd/mlbd-auth-service-spring.git`.
* Create `application.properties` file in `src/main/resources` folder.
* Open `application.properties.format` file in `src/main/resources` folder. Add all the properties from here to `application.properties` file with proper values.

#### Running the project
* Build application using command `mvn clean install`
* Run application using command `mvn spring-boot:run`
