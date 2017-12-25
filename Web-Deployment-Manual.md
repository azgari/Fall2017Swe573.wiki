## Web Deployment Manual
+ As a first step Heroku account must be created.
+ Heroku Toolbelt will be downlaoded.
+ Necessary dependencies will be created. 
*<dependency>

            <groupId>javax.servlet</groupId>

            <artifactId>javax.servlet-api</artifactId>

            <version>3.0.1</version>

            <scope>provided</scope>

        </dependency>

        <dependency>

            <groupId>com.github.jsimone</groupId>

            <artifactId>webapp-runner</artifactId>

            <version>7.0.22</version>

            <scope>provided</scope>

        </dependency>

	   <dependency>

	      <groupId>commons-logging</groupId>

	      <artifactId>commons-logging</artifactId>

	      <version>1.2</version>

       </dependency>
<plugin>

                <groupId>org.apache.maven.plugins</groupId>

                <artifactId>maven-war-plugin</artifactId>

                <version>2.2</version>

                <configuration>

                    <failOnMissingWebXml>false</failOnMissingWebXml>

                    <webappDirectory>${project.build.directory}/${project.artifactId}</webappDirectory>

                    <warName>${project.artifactId}</warName>

                </configuration>

            </plugin>

            <plugin>

                <groupId>org.apache.maven.plugins</groupId>

                <artifactId>maven-dependency-plugin</artifactId>

                <version>2.4</version>

                <executions>

                    <execution>

                        <phase>package</phase>

                        <goals><goal>copy-dependencies</goal></goals>

                        <configuration>

                            <includeArtifactIds>webapp-runner</includeArtifactIds>

                        </configuration>

                    </execution>

                </executions>

            </plugin>*
+ Heroku procfile will be created for deployment process. * (web: java $JAVA_OPTS -jar target/dependency/webapp-runner.jar --port $PORT target/*.war)*
+ Heroku login on command prompt.
+ WAR file will be created under Target file at Eclipse.
+ WAR file will be deployed to Heroku.
