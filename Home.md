##### Table of Contents
  * [Basic initialization](#basic-initialization)
  * [Static value injection](#static-value-injection)
  * [Reference injection](#reference-injection)
  * [JSR-303 validation](#jsr-303-validation)
  * [Persistence API](#persistence-api)
  * [Custom TypeCreator](#custom-typecreator)
  * [Custom Post Processors](#custom-postprocessor)
  * [Mockito (and other frameworks) integration](#mockito-integration)

## Preconditions

Let's operate within scope of provided two entity classes.
```java
class User {
    private long id;
    private String name;
    private Address address;
}
class Address {
    private long id;
    private String street;
}
```

Old way of writing tests... 
```java
public class TestUnit {
    
    private Address address;
    
    @Before
    public void init() {
        address = new Address();
        address.setStreet("Dark street");
    }
}
```
for complex object, with nested values, things are getting ugly - and that's when your jUnits are getting hard to read and mantain.

## Basic initialization

Same job done in a clean way...
```java
public class TestUnit {
    
    @Random
    private Address address;
    
    @Before
    public void init() {
        Randomito.init(this);
    }
}
```
Let's produce instance of User class with Address randomly populated

```java
public class TestUnit {
    
    /**
    * depth=2, we wish to perform recursive object creation.
    * by default the depth is 1, which would lead to null value of "address" property.
    */
    @Random(depth=2)
    private User user;
    
    @Before
    public void init() {
        Randomito.init(this);
    }
}
```
## Static value injection

Object is of no use for our tests if we do not know the values that it holds.

Let's set some static values for our User instance
 
```java
public class TestUnit {
    
    @Random
    @Random.SetValue(property = "name", value="John Doe")
    private User user;
    
    @Before
    public void init() {
        Randomito.init(this);
    }
}
```
Naturally, we can reference aggregated objects. Let's fill in user with street address.
```java
public class TestUnit {
    
    @Random(depth=2)
    @Random.Values({
        @Random.SetValue(property = "name", value="John Doe"),
        @Random.SetValue(property = "address.street", value="Long str")
    })
    private User user;
    
    @Before
    public void init() {
        Randomito.init(this);
    }
}
```
## Reference injection

Let's put the scenario in which two users share same address (and it's important to insert exact class instance).

```java
public class TestUnit {
    
    @Random
    @Random.SetValue(property = "address", referenceBy="sharedAddress")
    private User user1;
    
    @Random
    @Random.SetValue(property = "address", referenceBy="sharedAddress")
    private User user2;
    
    @Random
    private Address sharedAddress;
    
    @Before
    public void init() {
        Randomito.init(this);
    }
}
```

## JSR-303 validation

All generated objects are, by default, valid against JSR-303.

Supported annotations are as follows:

- javax.validation.constraints.AssertFalse
- javax.validation.constraints.AssertTrue
- javax.validation.constraints.DecimalMinMax
- javax.validation.constraints.Digits
- javax.validation.constraints.Future
- javax.validation.constraints.MinMax
- javax.validation.constraints.Null
- javax.validation.constraints.NotNull
- javax.validation.constraints.Past
- javax.validation.constraints.Size

To be added once proper 3rd party lib is found (which is not buggy..)
- javax.validation.constraints.Pattern

For now, using PostProcessor functionality, Pattern can be handled in numerous other way.

Example:

```java
public class Entity {
   @Size(min=6, max=10)
   private String stringValue;
}

public class TestUnit{
   @Random
   private Entity entity;
   
   @Before
   public void before() {
      Randomito.init(this);
   }

   @Test
   public void test() {
       entity.getStringValue(); // length is in between 6 and 10 characters, by default it would be around 100.
   }
}
```

To disable that functionality start the framework up as following:
```
Randomito.disableJsr303().init(this);
```

## Persistence API

Sometimes we are generating entities that are database related.
In this case we prefer to leave @Version and @Id annotated fields to null for the sake of usability.

By default, all generated objects which contain fields annotated by @Version and @Id are skipped while data population phase. To disable that functionality (and generate random values in those fields), init Randomito like that:

```
Randomito.disableNullifyIdAndVersion().init(this);
```
This will not register NullifyIdAndVersionPostProcessor in postprocessor chain, which will result in values not being nulled in post processing.


## Custom TypeCreator

TypeCreator is a way of instantiating objects that do not have default constructor specified (objects with default constructor are created "out of the box"). 

For this we are having @Random.PostProcessor annotation and TypeCreator interface.

Best way to ilustrate the solution is through code snippet.

```java
public class Entity {
    
    // default constructor is missing, we have only this...
    public Entity(String arg1, boolean arg2) {}
    
}

public class TestUnit {
    
    @Random.TypeCreator(forType = Entity.class)
    private TypeCreator creator = new TypeCreator() {
        @Override
        public Object newInstance() {
            return new Entity("dummy1", false);
        }
    };

    @Random
    private ObjectWithNoDefaultConstr obj;
    
    @Before
    public void init() {
        Randomito.init(this);
    }
}
```

## Custom PostProcessor

PostProcessor are meant to "customize" the value generation. They are assembled in the chain, and each and every generated object is being processed by them. 

Let's presume we need to handle field with system specific annotation (@CustomAnnotation).
  
```java
public class CustomAnnotationEntity {

   @CustomAnnotation 
   private String stringValue;
    
}

public class TestUnit {

    @Random.PostProcessor
    private PostProcessor postProcessor = new PostProcessor() {
        @Override
        public Object process(AnnotationInfo ctx, Object value) throws Exception {
            if( !ctx.isAnnotationPresent(CustomAnnotation.class)) {
                return value; // we cannot handle it, let's return old value
            }
            Object annotationValue = ctx.getAnnotation(CustomAnnotation.class).value();
            // we wish to add the "@annotated" string to generated value.
            return value +"@annotated";
        }
    };

    @Random
    private CustomAnnotationEntity entity;

    @Before
    public void init() {
        Randomito.init(this);
    }
}
```
PostProcessors are responsible for making sure that all generated objects are valid against JSR-303.
Instance of DefaultContext (which implements AnnotationInfo interface) is passed down to PostProcessor#process()).
so if developer is in need for more advanced operations the casting should occur.

## mockito integration

Since library is fully written using Java  Reflection API, the test integration process is seamless.
no custom junit runners, no byte manipulation is being used on the way.

Exemplary mockito use-case:

```java
@RunWith(MockitoJUnitRunner.class)
public class MockitoIntegrationTest {

    @Random
    @Random.Values({
            @Random.SetValue(property = "id", value = "1"),
            @Random.SetValue(property = "presetValue", value = "not-generated")
    })
    private Entity entity;

    @Mock
    private Service service;

    @Before
    public void beforeTest() {
        Randomito.init(this);
    }

    @Test
    public void testMockitoIntegration() {
        // given
        Mockito.doReturn(entity).when(service).getEntity(1L);
        // when
        Entity entity = service.getEntity(1L);
        // then
        assertThat(entity.id, is(1L));
        assertThat(entity.presetValue, is("not-generated"));
        assertThat(entity.generatedValue, is(notNullValue()));
    }

    static class Entity {
        Long id;
        String presetValue;
        String generatedValue;
    }

    static class Service {
        Entity getEntity(Long id) {
            throw new NotImplementedException("Boom!");
        }
    }
}
```