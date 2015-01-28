### Arcteryx-Validation-OVal  
Introduce OVal 1.84.

### Features
+ MessageResolver  
Add customized implementation ```OvalResourceBundleMessageResolver``` to resolve the problem which cannot find message from parent locale by original OVal ```ResourceBundleMessageResolver```.  
eg.  
Call ```ResourceBundleMessageResolver#addMessageBundle``` adding a bundle at locale ```en```, then call ```ResourceBundleMessageResolver#getMessage``` to get message, if current locale is ```en_US```, will not get message from its parent ```en``` automatically.

+ XMLConfiguration  
Add XMLConfiguration parser base on apache digester3.
	```java
	ClassPathDigesterXMLConfigurer configurer = ClassPathDigesterXMLConfigurer.INSTANCE;
	InputStream is = getClass().getResourceAsStream("test.xml");
	configurer.fromXML(is);
	is.close();
	```
```FileSystemDigesterXMLConfigurer``` also provided.  
If any customized check rule is added, and want to parse by XMLConfigurer, put the digester file as ```arcteryx/validation/oval/oval-check-extensions.xml```, here is a sample:
	```xml
	<digester-rules>
		<pattern value="upperCase">
			<object-create-rule classname="com.github.nest.arcteryx.validation.oval.constraint.UpperCaseCheck" />
			<!-- read properties and set into Check -->
			<include
				url="classpath:/com/github/nest/arcteryx/validation/oval/configuration/xml/oval-check-properties.xml" />
	
			<call-method-rule methodname="addCheck" targetoffset="1"
				paramcount="1" paramtypes="net.sf.oval.Check" />
			<call-param-rule paramnumber="0" stack-index="0" />
		</pattern>
	</digester-rules>
	```
XMLConfigurer will detect the additional digester file automatically.  
**Note:** Make sure the file is existed, and at least including one check rule, or Digester will throw exception when parsing configuration.

### Dependency
Depends on [arcteryx-common](https://github.com/bradwoo8621/nest/wiki/arcteryx-common) and OVal. 
Other jars are optional, import to project if using the features which provided by OVal EL support and path validation.
```xml
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-common</artifactId>
	<version>0.0.1</version>
</dependency>
<dependency>
	<groupId>net.sf.oval</groupId>
	<artifactId>oval</artifactId>
	<version>1.84</version>
</dependency>
<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-digester3</artifactId>
	<version>3.2</version>
</dependency>
<dependency>
	<groupId>javax.validation</groupId>
	<artifactId>validation-api</artifactId>
	<version>1.1.0.Final</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.codehaus.groovy</groupId>
	<artifactId>groovy-all</artifactId>
	<version>2.2.2</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>commons-jxpath</groupId>
	<artifactId>commons-jxpath</artifactId>
	<version>1.3</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.beanshell</groupId>
	<artifactId>bsh</artifactId>
	<version>2.0b5</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.mozilla</groupId>
	<artifactId>rhino</artifactId>
	<version>1.7R4</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-jexl</artifactId>
	<version>2.0.1</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.jruby</groupId>
	<artifactId>jruby</artifactId>
	<version>1.7.18</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>ognl</groupId>
	<artifactId>ognl</artifactId>
	<version>3.0.8</version>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>org.mvel</groupId>
	<artifactId>mvel2</artifactId>
	<version>2.2.2.Final</version>
	<optional>true</optional>
</dependency>
```