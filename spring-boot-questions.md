1
If you want to use the package in another package like dependency, delete the following in the pom file in the library pom.xml:

<plugin>

<groupId>org.springframework.boot</groupId>

<artifactId>spring-boot-maven-plugin</artifactId>

</plugin>

2 
For the jpa
fetchType.EAGER - All to-one relationship
get all elements of a relationship when selecting the root entity
fetchType.LAZY - All to-many relationship

