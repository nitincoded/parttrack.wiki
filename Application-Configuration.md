Sample application configuration:

> logging.file = PartTrack.log
> #logging.path = /tmp
> #Note: Setting both file and path will cause Spring Boot to ignore both

> #logging.level.=DEBUG #Root level
> logging.level.org.springframework.web=ERROR
> logging.level.com.katkam=TRACE

> # Logging pattern for the console
> #logging.pattern.console= "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"

> # Logging pattern for file
> #logging.pattern.file= "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"



> #For all those who prefer yaml to properties
> #application.yml
> #logging:
> #  level:
> #    ROOT: DEBUG #Root level
> #    org.springframework.web: ERROR
> #    com.katkam: TRACE
> #  pattern:
> #    console: "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"
> #    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
> #  file: PartTrack.log

> #To override Spring's logging, create logback.xml in the root of the resources. If Logback is available it is the first choice for Spring Boot