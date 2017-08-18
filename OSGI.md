**OSGi Component**
* If you want the life of your object to be managed by the OSGi container, you should declare it as a component. Using DS annotations, you could make a POJO a OSGi component by annotating it with@Component With this, you will get the ability to start, stop and configure the component using the felix web console.

**OSGi Service**
* OSGi components can be made as OSGi service by marking it with @Service annotation. All it mandates is that an interface – Services should implement an interface (1 or more). When you mark a component as service, you could refer (call) this service from other osgi components.

**OSGi Component Vs Service**

* All objects managed by OSGi container are components. You qualify components as services. This means that all services are components but not vice-versa.
Components can refer/call (using container injection – @Reference) other services but not components. In other words, a component cannot be injected into another component / service. Only services can be injected into another component.

* OSGI Modules
* Module Structure: A JAR File with a Manifest
