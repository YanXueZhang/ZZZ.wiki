
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.tbg</groupId>
  <artifactId>anotherYou</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  
  <parent>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-parent</artifactId>
     <version>1.5.6.RELEASE</version>
  </parent>
  
  <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <java.version>1.8</java.version>
    </properties>
  
  <dependencies>
     <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
     </dependency>
     
     <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
     </dependency>
     <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jdbc</artifactId>
     </dependency>
     
      <dependency>
         <groupId>org.mybatis.spring.boot</groupId>
         <artifactId>mybatis-spring-boot-starter</artifactId>
         <version>1.0.0</version>
      </dependency>
     
<!--      <dependency> -->
<!--         <groupId>org.springframework.boot</groupId> -->
<!--         <artifactId>spring-boot-starter-jdbc</artifactId> -->
<!--      </dependency> -->
<!--      <dependency> -->
<!--     	<groupId>com.h2database</groupId> -->
<!--    	    <artifactId>h2</artifactId> -->
<!-- 	 </dependency> -->
     
     <dependency>
	    <groupId>org.mybatis.generator</groupId>
	    <artifactId>mybatis-generator-core</artifactId>
	    <version>1.3.2</version>
	</dependency>
     
     <dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-thymeleaf</artifactId>
	 </dependency>
  </dependencies>
  
  <build>
        <resources>
            <resource>
                <directory>${basedir}/config/${build.profile.id}/</directory>
            </resource>
            <resource>
                <directory>${basedir}/src/main/resources/</directory>
            </resource>
        </resources>
		<plugins>
			<plugin>
				<groupId>org.mybatis.generator</groupId>
				<artifactId>mybatis-generator-maven-plugin</artifactId>
				<version>1.3.2</version>
				<configuration>
					<verbose>true</verbose>
					<overwrite>true</overwrite>
				</configuration>
			</plugin>
			
			<plugin>  
            	<groupId>org.apache.maven.plugins</groupId>  
            	<artifactId>maven-jar-plugin</artifactId>  
            	<version>2.3.2</version>  
            	<configuration>  
                	<archive>  
                    	<manifest>  
                        	<!--change addClasspath to true if daks is desktop version-->  
                        	<addClasspath>true</addClasspath>  
                        	<classpathPrefix>lib/</classpathPrefix>  
                        	<mainClass>anotherYou.AnotherYouServiceApplication</mainClass>  
                        	<addDefaultImplementationEntries>true</addDefaultImplementationEntries>  
                        	<addDefaultSpecificationEntries>true</addDefaultSpecificationEntries>  
                    	</manifest>  
                    	<manifestEntries>  
                        	<Permissions>${Permissions}</Permissions>  
                        	<Caller-Allowable-Codebase>${Caller-Allowable-Codebase}</Caller-Allowable-Codebase>  
                    	</manifestEntries>  
                	</archive>  
            	</configuration>  
        	</plugin>  
	        <plugin>  
	            <groupId>org.apache.maven.plugins</groupId>  
	            <artifactId>maven-dependency-plugin</artifactId>  
	            <version>2.3</version>  
	            <executions>  
	                <execution>  
	                    <id>copy-dependencies</id>  
	                    <phase>package</phase>  
	                    <configuration>  
	                        <overWriteReleases>false</overWriteReleases>  
	                        <overWriteSnapshots>false</overWriteSnapshots>  
	                        <overWriteIfNewer>true</overWriteIfNewer>  
	                        <outputDirectory>  
	                            ${project.build.directory}/lib  
	                        </outputDirectory>  
	                    </configuration>  
	                    <goals>  
	                        <goal>copy-dependencies</goal>  
	                    </goals>  
	                </execution>  
	            </executions>  
	        </plugin>  
		</plugins>
           
    </build>
    
    
    <profiles>
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <build.profile.id>dev</build.profile.id>
            </properties>
        </profile>
    </profiles>

</project>