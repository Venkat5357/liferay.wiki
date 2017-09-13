Liferay Service Builder :-

* model driven code generation tool to generate service layer through ORM
* builds on top of spring and hibernate.
* takes xml as input and generate model,persistance and service layer.
* generates common code for needed to implement CRUD Operations.
* Automatically generated local and remote services
* Automatically generated Hibernate and Spring configurations.
* define all your entities and finder methods in service.xml and build services.it will generate service.jar file.
* Service Builder uses Spring dependency injection for making service implementation classes available at runtime and uses Spring AOP for database transaction management.
* service builder uses the Hibernate persistence framework for object-relational mapping.
* Finder methods retrieve entity objects from the database based on specified parameters. - create methods to fetch,find,remove and count entity instances.
* Service Builder also provides built-in caching support. Liferay caches objects at three levels: entity, finder, and Hibernate - cache-enabled=true attribute of your entity’s <entity>.

how service builder works 

* define all your entities and columns  in service-xml and any finder methods.
* Since the namespace value above is Event, the names of the database tables created for the entities start with Event_ as their prefix/.
* set local service attribute to true.(Local services can only be invoked from the Liferay server on which they’re deployed))- default is false
* The default value for remote service is true. - 
* Once run Service Builder, it generates finder-related methods (fetchByGroupId, findByGroupId, removeByGroupId, countByGroupId) for the your entities in the *Persistence and *PersistenceImpl classes.

* generates services for these entities in two folder locations - service,src 

* service package  - contains utility classes and interfaces. All the classes and interfaces in the service folder are packaged in a .jar file.
* src package - contains the implementation of the interfaces 

You won’t have to customize more than three classes for each entity. These customizable classes are *LocalServiceImpl, *ServiceImpl, and *ModelImpl.

Persistence

Persistence: persistence interface that defines CRUD methods for the Event entity such as create, remove, countAll, find, findAll, etc.
PersistenceImpl: persistence implementation class that implements Persistence.
EventUtil:  persistence utility class that wraps PersistenceImpl and provides direct access to the database for CRUD operations. This utility should only be used by the service layer; in your portlet classes, use EventLocalServiceUtil or EventServiceUtil instead.

Local Service :- 

LocalService - local service interface.
LocalServiceImpl- This is the only class in the local service that you should modify manually. You can add custom business logic here. For any custom methods added here, Service Builder adds corresponding methods to the EventLocalService interface the next time you run it.
LocalServiceBaseImpl - local service base implementation. This is an abstract class. Service Builder injects a number of instances of various service and persistence classes into this class.
LocalServiceUtil - local service utility class which wraps EventLocalServiceImpl and serves as the primary local access point to the service layer.
LocalServiceWrapper - class is designed to be extended and it allows developers to customize the local Event services.

Model : - 
EventImpl - You can use this class to add helper methods and application logic to your model. If you don’t add any helper methods or application logic, only the auto-generated field getters and setters are available. Whenever you add custom methods to this class.

- Liferay provides a counter service which you call to obtain a unique ID for each new Event entity.



 Explain high level steps for implementing Custom SQL? 
 - Service Builder allows developers to define custom SQL queries in an XML file and to implement custom finder methods to run the queries.
 - Create default.xml fine in src/custom-sql folder 


Service Builder - 7

Use : compileOnly project(":modules:employee-service:employee-service-api") in build.gradle to service builder or external dependency lib dependency in OSGi module.