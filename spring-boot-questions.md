If you want to use the package in another package like dependency, delete the following in the pom file in the library pom.xml:

<plugin>

<groupId>org.springframework.boot</groupId>

<artifactId>spring-boot-maven-plugin</artifactId>

</plugin>