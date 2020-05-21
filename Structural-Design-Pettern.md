Adapter design pattern
----------------------

__Reference:__

* Book: https://proquestcombo-safaribooksonline-com.ezproxy.torontopubliclibrary.ca/book/programming/9781788299459/the-adapter-design-pattern/b7c80ce9_90bb_4ce6_9479_1c4b91bf87c0_xhtml

* Video: https://www.linkedin.com/learning/spring-design-patterns/the-adapter-pattern?u=2169170

__Definition__

>Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.
>
>-GoF Design Patterns: Elements of Reusable Object-Oriented Software

__Benifit:__

* allows you to communicate and interact with two or more incompatible objects
* promotes the reusability of older existing functionalities in your application

>Suppose you have different types of electric plugs such as cylindrical and rectangular plugs, as shown in the following figure. You can use an adapter in between to fit a rectangular plug in a cylindrical socket assuming voltage requirements are met:

<img src="https://github.com/JongkukJayLee/JavaSpringDesignPattern/blob/master/images/adapt/ad1.jpg" width="65%" height="65%">

(Source: Spring 5 Design Patterns)

__UML diagram:__

<img src="https://github.com/JongkukJayLee/JavaSpringDesignPattern/blob/master/images/adapt/ad3.jpg" width="65%" height="65%">

* The Target Interface: This is the desired interface class that will be used by the clients
* The Adapter class: This class is a wrapper class that implements the desired target interface and modifies the specific * request available from the Adaptee class
* The Adaptee class: This is the class that is used by the Adapter class to reuse the existing functionalities and modify them for desired use
* Client: This class will interact with the Adapter class

__Create Strategy:__

<img src="https://github.com/JongkukJayLee/JavaSpringDesignPattern/blob/master/images/adapt/ad2.jpg" width="65%" height="65%">

(1) Create two interfaces and concrete classes, which share the same method (in this case doAction)

* We can say one is a source interface, and another is a target interface.
* For example, a source interface is a legacy class, and a target interface is a new class.

(2) Create an Adapter (Wrapper) class implementing the target interface

(3) Inject the source class to the target class 

(4) Override the methods of the target class, which redefine the methods of the source class.   


>In the below source code, interfaces of Apple and Orange have different behaviors, but through redefining eat() method of Apple with peel() and eat(), we can reuse Orange interface like Apple interface in the same manner.

```java
public class AppleAdapter implements Apple {
    private final Orange orange;

    public AppleAdapter(Orange orange){
        super();
        this.orange = orange;
    }

    @Override
    public String getVariety() {
        return orange.getVariety();
    }

    @Override
    public void eat() {
        orange.peel();
        orange.eat();
    }
}
```

__Use in Spring:__

* Used often in Spring integration when dealing with Channel Adapters for communication with different systems
* Used in internal operations of AspectJ and used during load

(Source: Spring: Design Patterns from Linkedin Learning)


__Other use cases of Adapter design pattern in Spring __

* JpaVendorAdapter
* HibernateJpaVendorAdapter
* HandlerInterceptorAdapter
* MessageListenerAdapter
* SpringContextResourceAdapter
* ClassPreProcessorAgentAdapter
* RequestMappingHandlerAdapter
* AnnotationMethodHandlerAdapter
* WebMvcConfigurerAdapter

