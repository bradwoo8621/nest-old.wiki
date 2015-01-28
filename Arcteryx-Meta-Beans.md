### Arcteryx-Meta-Beans
Provide the basic operations of bean, including create/destroy/sort/find/validate.

### Feature
##### Bean Descriptor Context
```IBeanDescriptorContext``` to maintain all bean descriptors.
##### Bean descriptor
```IBeanDescriptor``` to provide methods to get creator/destoryer/validator/finder directly using the pre-defined operator code.  
Bean can be registered into context via ```IResourceDescriptorContext.register(IResourceDescriptor)```. Or by spring configuration,
```xml
<bean id="beans.context"
	class="com.github.nest.arcteryx.meta.beans.internal.BeanDescriptorContext"
	scope="singleton">
	<property name="descriptors">
		<list>
			<ref bean="PreloadedBean" />
		</list>
	</property>
</bean>
<bean id="PreloadedBean"
	class="com.github.nest.arcteryx.meta.beans.internal.SpringCachedBeanDescriptor"
	scope="singleton" p:name="PreloadedBean" p:description="A preloaded bean"
	p:springContextId="Beans.PreloadedBean" p:springBeanId="PreloadedBean.preload"
	p:cacheName="PreloadedBean" p:resourceClass="com.github.nest.arcteryx.meta.beans.PreloadedBean">
</bean>
```
##### Operator Provider
Four default operator providers,
* ```BeanCreatorProvider```, create bean,
* ```BeanDestroyerProvider```, destory bean,
* ```HibernateBeanValidatorProvider```, validate bean by Hibernate Validator,
* ```OValBeanValidatorProvider```, validate bean by OVal.  

Default provider codes have be pre-defined, can be reached by its interface's constant ```CODE```, like ```IBeanCreator.CODE```. There are SOME default codes: ```IBeanDestroyer```, ```IBeanValidator```, ```IBeanFinder```, ```IBeanCreator```, ```IBeanIdentityExtracter```, ```IBeanCacheProvider```, etc.  
Providers can be registered into context via ```IResourceDescriptorContext.registerOperatorProvider(IOperatorProvider, String)```. Or by spring configuration,  
```xml
<bean id="beans.context"
	class="com.github.nest.arcteryx.meta.beans.internal.BeanDescriptorContext"
	scope="singleton">
	<!-- operator providers -->
	<property name="operatorProviders">
		<map>
			<entry>
				<key>
					<util:constant
						static-field="com.github.nest.arcteryx.meta.beans.IBeanCreator.CODE" />
				</key>
				<bean
					class="com.github.nest.arcteryx.meta.beans.internal.providers.BeanCreatorProvider" />
			</entry>
		</map>
	</property>
</bean>
```
Or registered with special operator code.
##### Bean Creator
```BeanCreator``` provides how to create a special bean via its configuration.
* ```BeanCreator.create()```, create by default values. Default value is defined in ```IBeanPropertyDescriptor``` with ```defaultValue``` and ```defaultValueFormat```, also can be configured by spring via their setters. ```defaultValueFormat``` is used to format ```defaultValue``` when the property is date type, format the string value by java ```SimpleDateFormat```. if the value of ```defaultValue``` is "now", treat as current system time.
* ```BeanCreator.create(Class<?>[], Object[])```, create by appointed constructors. After construct the bean, properties which is null will be set using default values.
* ```BeanCreator.create(Map<String, Object>)```, create by given initial values. Properties which is null will be set using default values.
* ```BeanCreator.create(Object...)```, using the types of parameters to find the constructor and create. After construct the bean, properties which is null will be set using default values.
* ```BeanCreator.fillWithDefaultValues(T)```, fill object with default values, only for properties which is null.

##### Bean Destroyer
```BeanDestoyer```, do nothing.

##### Bean Finder
```CachedBeanFinder```, only applies to ```CachedBeanDescriptor```, call ```IBeanCacheProvider``` to find bean by given ```IBeanIdentity```.  
Also a default spring configured ```SpringCachedBeanDescriptor``` provided.  
eg. Define cached bean instances via spring,  
```xml
<util:list id="PreloadedBean.preload">
	<bean class="com.github.nest.arcteryx.meta.beans.PreloadedBean"
		p:id="001" p:name="Test Bean 001" />
	<bean class="com.github.nest.arcteryx.meta.beans.PreloadedBean"
		p:id="002" p:name="Test Bean 002" />
	<bean class="com.github.nest.arcteryx.meta.beans.PreloadedBean"
		p:id="003" p:name="Test Bean 003" />
</util:list>
```
Define Ehcache,  
```xml
<bean id="CacheManager"
	class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean" />

<bean id="Cache.PreloadedBean" class="org.springframework.cache.ehcache.EhCacheFactoryBean"
	p:cacheManager-ref="CacheManager" p:cacheName="PreloadedBean"
	p:eternal="true" p:timeToLiveSeconds="0" p:timeToIdleSeconds="0"
	p:memoryStoreEvictionPolicy="LFU" p:maxElementsInMemory="100"
	p:overflowToDisk="false" />
```
Define beans,  
```xml
<bean id="beans.context"
	class="com.github.nest.arcteryx.meta.beans.internal.BeanDescriptorContext"
	scope="singleton">
	<property name="descriptors">
		<list>
			<ref bean="PreloadedBean" />
		</list>
	</property>
</bean>

<bean id="PreloadedBean"
	class="com.github.nest.arcteryx.meta.beans.internal.SpringCachedBeanDescriptor"
	scope="singleton" p:name="PreloadedBean" p:description="A preloaded bean"
	p:springContextId="Beans.PreloadedBean" p:springBeanId="PreloadedBean.preload"
	p:cacheName="PreloadedBean" p:resourceClass="com.github.nest.arcteryx.meta.beans.PreloadedBean">
	<property name="properties">
		<list>
			<bean class="com.github.nest.arcteryx.meta.internal.PropertyDescriptor"
				p:name="id" p:description="ID of bean" />
			<bean class="com.github.nest.arcteryx.meta.internal.PropertyDescriptor"
				p:name="name" p:description="Name of bean" />
		</list>
	</property>
	<property name="operators">
		<list>
			<!-- finder -->
			<bean
				class="com.github.nest.arcteryx.meta.beans.internal.CachedBeanFinder" />
			<!-- cache provider -->
			<bean
				class="com.github.nest.arcteryx.meta.beans.internal.SpringEhCacheBeanCacheProvider"
				p:springContextId="Cache" p:springCacheManagerId="CacheManager">
			</bean>
			<bean
				class="com.github.nest.arcteryx.meta.beans.PreloadedBeanIdentityExtracter" />
			<bean class="com.github.nest.arcteryx.meta.beans.internal.BeanSorter"
				p:cached="true" p:code="sorter">
				<property name="comparator">
					<bean
						class="com.github.nest.arcteryx.meta.beans.PreloadedBeanComparator" />
				</property>
			</bean>
		</list>
	</property>
</bean>
```
Access in java,  
```java
// initialize context
Context.createApplicationContextByClassPath("Beans.PreloadedBean", "/PreloadedBeans.xml");
Context.createApplicationContextByClassPath("Cache", "/cache.xml");
Context.createApplicationContextByClassPath("TestPreloadedBeans", "/TestBeans.xml");
// get context and descriptor
IBeanDescriptorContext context = Context.getContext("TestPreloadedBeans").getBean("beans.context",
		BeanDescriptorContext.class);
ICachedBeanDescriptor descriptor = context.get(PreloadedBean.class);
// find bean by identity
IBeanFinder finder = descriptor.getFinder();
BeanID id = new BeanID();
id.setId("001");
PreloadedBean bean = finder.find(id);
assertEquals("Test Bean 001", bean.getName());
// get sorted beans
IBeanSorter sorter = descriptor.getSorter("sorter");
List<PreloadedBean> beans = sorter.sort();
assertEquals(3, beans.size());
assertEquals("Test Bean 003", beans.get(0).getName());
assertEquals("Test Bean 002", beans.get(1).getName());
assertEquals("Test Bean 001", beans.get(2).getName());
```

##### Bean Validator
The most important part of meta-beans.
###### IValidationConfigurationInitializer  
Configure validation configuration initializer via spring,  
```xml
<bean id="beans.context"
	class="com.github.nest.arcteryx.meta.beans.internal.BeanDescriptorContext"
	scope="singleton" init-method="afterBeanContextInitialized">
	<property name="validationConfigurationInitializer">
		<bean
			class="com.github.nest.arcteryx.meta.beans.internal.validators.hibernate.HibernateValidationConfigurationInitializer">
			<!-- just for a sample, default convertor initialized by itself. only 
				the convertor which is customized need to be declared here -->
			<property name="convertors">
				<list>
					<bean
						class="com.github.nest.arcteryx.meta.beans.internal.validators.hibernate.convertors.NotNullConvertor" />
				</list>
			</property>
		</bean>
	</property>
</bean>
```
```OValValidationConfigurationInitializer``` also provided.
###### Constraints
14 constraints provided, under ```com.github.nest.arcteryx.meta.beans.constraints```, which implements ```IConstraint```.  
* One bean level: ```BeanScriptConstraint```,
* Property level: ```DateRangeConstraint```, ```EmailConstraint```, ```LengthConstraint```, ```NotBlankConstraint```, ```NotEmptyConstraint```, ```NotNegativeConstraint```, ```NotNullConstraint```, ```NumberFormatConstraint```, ```PropertyScriptConstraint```, ```SizeConstraint```, ```TextFormatConstraint```, ```TheNumberConstraint```, ```AssertValidConstraint```.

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