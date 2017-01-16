**Install Maven**
* compile project - /Users/ivyding/Downloads/apache-maven-3.3.9/bin/mvn package

* brew install maven - terminal

* install Intellij   - download the package and install it

* create project in Intellij, create a new project, select the maven project

* Add library by editing the pom.xml and get the groupId, artifactId, version from http://search.maven.org/, and 
  then run mvn package in terminal

    <dependencies>

        <dependency>

                <groupId>mysql</groupId>

                <artifactId>mysql-connector-java</artifactId>

                <version>5.1.6</version>

        </dependency>

    </dependencies>

Add the following things in the pom.xml to make a jar runnable 
   
       <build>

        <plugins>

            <plugin>

                <artifactId\>maven-assembly-plugin</artifactId>

                <configuration>

                    <descriptorRefs>

                        <descriptorRef>jar-with-dependencies</descriptorRef>

                    </descriptorRefs>

                    <archive>

                        <manifest>

                            <mainClass>uk.ac.ebi.ega.JA5</mainClass>

                        </manifest>

                    </archive>

                </configuration>

                <executions>

                    <execution>

                        <phase>package</phase>
                       
                        <goals>

                            <goal>single</goal>
                        
                        </goals>

                    </execution>

                </executions>

            </plugin>

        </plugins>

    </build>

**Create maven project**
mvn -B archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DgroupId=uk.ac.ebi.ega -DartifactId=fileImporter


      



