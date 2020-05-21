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

__Use in Spring:__

* Used often in Spring integration when dealing with Channel Adapters for communication with different systems
* Used in internal operations of AspectJ and used during load

(Source: Spring: Design Patterns from Linkedin Learning)



