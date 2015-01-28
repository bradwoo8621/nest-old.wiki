### Arcteryx-Meta-Beans
Provide the basic operations of bean, including create/destroy/sort/find/validate.

### Feature
##### IBeanDescriptorContext
To maintain all bean descriptors.
##### IBeanDescriptor
Add methods to get creator/destoryer/validator/finder directly.
#####

### Dependency
```xml
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-meta</artifactId>
	<version>0.0.1</version>
</dependency>
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-context</artifactId>
	<version>0.0.1</version>
</dependency>
<dependency>
	<groupId>net.sf.ehcache</groupId>
	<artifactId>ehcache</artifactId>
	<version>2.9.0</version>
</dependency>
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-context-support</artifactId>
	<version>4.1.3.RELEASE</version>
</dependency>
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-validation-hibernate</artifactId>
	<version>0.0.1</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-validation-oval</artifactId>
	<version>0.0.1</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.codehaus.groovy</groupId>
	<artifactId>groovy-all</artifactId>
	<version>2.2.2</version>
	<scope>test</scope>
</dependency>
```