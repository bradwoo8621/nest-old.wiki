### Arcteryx-Validation-Hibernate

Introduce Hibernate Validator 5.1.3.Final.  
No special implementation or enhancement in this project.  


### Dependency
Depends on glashfish el-impl and groovy for EL support. Hibernate Validator can support other EL languages through import language jars.  
```xml
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-validator</artifactId>
	<version>5.1.3.Final</version>
</dependency>
<dependency>
	<groupId>org.glassfish.web</groupId>
	<artifactId>el-impl</artifactId>
	<version>2.2.1-b05</version>
</dependency>
<dependency>
	<groupId>javax.validation</groupId>
	<artifactId>validation-api</artifactId>
	<version>1.1.0.Final</version>
</dependency>
<dependency>
	<groupId>org.codehaus.groovy</groupId>
	<artifactId>groovy-all</artifactId>
	<version>2.2.2</version>
	<optional>true</optional>
</dependency>
```

