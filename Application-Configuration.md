Sample application configuration (application.properties):

```
logging.file = PartTrack.log
logging.level.=ERROR
logging.level.org.springframework.web=ERROR
logging.level.com.katkam=TRACE
logging.pattern.console= "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"
logging.pattern.file= "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
```

Sample application configuration (application.yml):
```
logging:
  level:
    ROOT: DEBUG #Root level
    org.springframework.web: ERROR
    com.katkam: TRACE
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
  path: /tmp
```
To override Spring's logging, create logback.xml in the root of the resources; if Logback is available it is the first choice for Spring Boot.

Note: Setting both logging.file and logging.path will cause Spring Boot to ignore both

See: [[https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html]]


Create a db.properties file in the current working directory or app's classpath root containing dbdriver, jdbcurl and dbdialect:
```
dbdriver=com.mysql.jdbc.Driver
jdbcurl=jdbc:mysql://localhost:3306/parttrack?serverTimezone=Asia/Dubai&user=root&password=pepsi
dbdialect=org.hibernate.dialect.MySQLDialect
```

The db.properties file is loaded using a FileInputStream object and the Properties.load method. See: [[https://www.mkyong.com/java/java-properties-file-examples/]]