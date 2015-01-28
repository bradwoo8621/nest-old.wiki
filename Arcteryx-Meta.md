### Arcteryx-Meta
***Treat everything as a resource.***

### Features
Provide ```IResourceDescriptor``` to describe a resource, including ```IPropertyDescriptor``` to describe the properties of resource, and ```IResourceOperator``` to describe the behaviors of resource.  
Provide ```IResourceDescriptorContext``` to maintain a set of resources.

### Dependency
[arcteryx-context](https://github.com/bradwoo8621/nest/wiki/Arcteryx-Context) is optional.
```xml
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-context</artifactId>
	<version>0.0.1</version>
	<scope>test</scope>
</dependency>
<dependency>
	<groupId>com.github.nest</groupId>
	<artifactId>arcteryx-common</artifactId>
	<version>0.0.1</version>
</dependency>
```