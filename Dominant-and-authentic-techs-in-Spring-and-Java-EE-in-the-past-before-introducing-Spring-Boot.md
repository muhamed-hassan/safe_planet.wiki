![230324599-295fff09-864e-47cd-b42b-d492ad8a805a](https://user-images.githubusercontent.com/17825804/232294298-84bd92ea-d6d0-45fd-9fe4-0dfb6b4ea0a9.png)
![Apache_Tomcat_logo svg](https://user-images.githubusercontent.com/17825804/232981378-393762f8-ee88-4a6f-be3b-12e379cbc034.png)

# [Spring](https://en.wikipedia.org/wiki/Spring_Framework) over [Tomcat](https://en.wikipedia.org/wiki/Apache_Tomcat):
* [spring-web-mvc](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#web.servlet), 
* [spring-data-jpa](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#data.sql.jpa-and-spring-data), 
* [spring-jms](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#messaging.jms)

***

![javaee_thumb](https://user-images.githubusercontent.com/17825804/232294330-26fc12d1-cc22-4359-901a-0a461b07d0da.jpg)
![GlassFish_logo svg](https://user-images.githubusercontent.com/17825804/232981398-7a29cb5b-f716-4f36-8400-c58072b38d1b.png)

# [Java EE](https://en.wikipedia.org/wiki/Jakarta_EE) over [Glassfish](https://en.wikipedia.org/wiki/GlassFish):
* [JAX-RS](https://en.wikipedia.org/wiki/Jakarta_RESTful_Web_Services), 
* [EJB](https://en.wikipedia.org/wiki/Enterprise_JavaBean), 
* [JPA](https://en.wikipedia.org/wiki/Java_Persistence_API),
* [JMS](https://en.wikipedia.org/wiki/Jakarta_Messaging)
 
***
***

![Apache_Maven_logo svg](https://user-images.githubusercontent.com/17825804/232294361-7521ec63-0855-41bc-ae69-d39f78a1983c.png)

Beside [**Maven**](https://en.wikipedia.org/wiki/Apache_Maven) as a dependency management tool 🔧 🔨 🗜 🧰

***
***

Assuming you have the username of a sys-admin role to the target-deployment-machine.

# Preparing the target-deployment-machine that made via the `linux system admin`:

* Open your terminal, then navigates to the target-deployment-machine
  - `ssh <EXAMPLE_USERNAME>@<IP_ADDRESS_OF_TARGET_DEPLOYMENT_MACHINE>`

* Download the [app-server](https://en.wikipedia.org/wiki/Application_server) archive from its official website whether you're working with apache-tomcat or glassfish using [**wget**](https://www.gnu.org/software/wget/manual/wget.html)
  - `wget <DOWNLOAD_URL_OF_APACHE_TOMCAT_ARCHIVE>` **`OR`**
  - `wget <DOWNLOAD_URL_OF_GLASSFISH_ARCHIVE>`

* Unarchive it using [**tar**](https://www.commandlinux.com/man-page/man1/tar.1.html) or [**unzip**](https://linux.die.net/man/1/unzip)
  - `tar xf <APACHE_TOMCAT_ARCHIVE>.tar` **`OR`**
  - `unzip <GLASSFISH_ARCHIVE>.zip`

* Copy the unarchived app-server into **`/opt`** directory
  - `cp <APACHE_TOMCAT_DIRECTORY_PATH> /opt` **`OR`**
  - `cp <GLASSFISH_DIRECTORY_PATH> /opt`

* Set an environment variable in the system that refers to the app-server directory path that you already unarchived:
  - `sudo nano /etc/environment` open the **/etc/environment** file as root-user using nano
    - `TOMCAT_HOME` refers to the path of app-server directory 
      - `TOMCAT_HOME="/opt/APACHE_TOMCAT_DIRECTORY"` write this environment variable, then save and exit the file
    - **`OR`**
    - `GLASSFISH_HOME` refers to the path of app-server directory
      - `GLASSFISH_HOME="/opt/GLASSFISH_DIRECTORY"` write this environment variable, then save and exit the file
  - `source /etc/environment` reload the environment

# Manual software deployment mechanism that made via the `linux system admin`:

* Open your terminal, then navigates to the target-deployment-machine
  - `ssh <EXAMPLE_USERNAME>@<IP_ADDRESS_OF_TARGET_DEPLOYMENT_MACHINE>`

* Cleaning phase:
  - Undeploy the running app from the app-server whether you're working with apache-tomcat or glassfish

* Moving the latest version of deployment-package ([WAR file](https://en.wikipedia.org/wiki/WAR_(file_format))) into the target-deployment-machine phase:
  - Generate the WAR file
    - configure maven's pom.xml
      - add this xml element `<packaging>war</packaging>` that has `project` xml element as a parent
    - run `mvn clean package`
      - check the "target" directory under the project's directory, you shall find `appName.war` file get generated
  - Move it into the target-deployment-machine
    - `scp /SOURCE_PATH_OF_WAR_FILE <EXAMPLE_USERNAME>@<IP_ADDRESS_OF_TARGET_DEPLOYMENT_MACHINE>:/DESTINATION_PATH_OF_WAR_FILE`

* Start up the deployment-package phase:
  - Navigate to the app-server directory
  - Use app-server specific commands to start it up properly whether you're working with apache-tomcat or glassfish
    - `$TOMCAT_HOME/bin/catalina.sh start` **`OR`**
    - `$GLASSFISH_HOME/bin/asadmin start-domain`

***

# Tomcat:

### Undeploy a WAR file

```
cd $TOMCAT_HOME/bin
./catalina.sh undeploy
./catalina.sh stop
```

### Deploy a WAR file

```
cp <DEPLOYMENT_PACKAGE_NAME>.war $TOMCAT_HOME/webapps
cd $TOMCAT_HOME/bin
./catalina.sh start
```

# Glassfish:

### Undeploy a WAR file

```
cd $GLASSFISH_HOME/bin
./asadmin undeploy 
```

### Deploy a WAR file

```
cd $GLASSFISH_HOME/bin
./asadmin deploy ../../<DEPLOYMENT_PACKAGE_NAME>.war
```

***
***

![ubuntu1](https://github.com/user-attachments/assets/2bfec47a-ceae-4ce4-8f8e-9ce0daf2106e)


