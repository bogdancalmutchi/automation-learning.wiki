### Spring @Component annotation
Spring can automatically scan a package for beans if component scanning is enabled. Here’s the simple way to do that with Java configuration:

```java
@Configuration  
@ComponentScan("com.baeldung")  
public class JavaConfig {  
     ...  
 }
```  

Using the the **@ComponentScan** annotation means that Spring will search for any annotated classes within the com.baeldung package and its subpackages.

**@Component** is the most generic annotation, simply ensuring that the class will be found during classpath scanning and that it will be registered in the context as a bean:
```java	
@Component
public class Foo {
    ...
}
```

### Spring @Bean annotation

There are several ways to configure beans in a Spring container. You can declare them using XML configuration. You can declare beans using the **@Bean** annotation in a configuration class.

Or you can mark the class with one of the annotations from the org.springframework.stereotype package and leave the rest to component scanning.

### Spring @Autowired annotation
Starting with Spring 2.5, the framework introduced a new style of Dependency Injection driven by **@Autowired** Annotations. This annotation allows Spring to resolve and inject collaborating beans into your bean.
Once annotation injection is enabled, autowiring can be used on properties, setters, and constructors.

By default, Spring resolves **@Autowired** entries by type. If more than one beans of the same type are available in the container, the framework will throw a fatal exception indicating that more than one bean is available for autowiring.

**In our case:** As a fallback Spring uses the bean name as a default qualifier value.

So by defining the bean property name, Spring matches that to the implementation and injects that specific implementation when it is constructed:

```java
@Autowired  
SomePage somePage;
```
### Spring @Value annotation
This annotation can be used for injecting values into fields in Spring-managed beans and it can be applied at the field or constructor/method parameter level.

To describe different kinds of usage for this annotation, we need to configure a simple Spring application configuration class.

And naturally, we’ll need a properties file to define the values we want to inject with the **@Value** annotation. And so, we’ll first need to define a property source in our configuration class – with the properties file name.

As a basic and mostly useless usage example we can only inject “string value” from the annotation to the field:
```java	
@Value("string value")
private String stringValue;
```

Using the **@PropertySource** annotation allows us to work with values from properties files with the **@Value** annotation. In the following example we get “Value got from the file” assigned to the field:
```java	
@Value("${value.from.file}")
private String valueFromFile;
```

We can also set the value from system properties with the same syntax. Let’s assume that we have defined a system property named systemValue and look at the following sample:
```java	
@Value("${systemValue}")
private String systemValue;
```

Default values can be provided for properties that might not be defined. In this example the value “some default” will be injected:
```java	
@Value("${unknown.param:some default}")
private String someDefault;
```