**OSGi Component**
* If you want the life of your object to be managed by the OSGi container, you should declare it as a component. Using DS annotations, you could make a POJO a OSGi component by annotating it with@Component With this, you will get the ability to start, stop and configure the component using the felix web console.

**OSGi Service**
* OSGi components can be made as OSGi service by marking it with @Service annotation. All it mandates is that an interface – Services should implement an interface (1 or more). When you mark a component as service, you could refer (call) this service from other osgi components.

**OSGi Component Vs Service**

* All objects managed by OSGi container are components. You qualify components as services. This means that all services are components but not vice-versa.
Components can refer/call (using container injection – @Reference) other services but not components. In other words, a component cannot be injected into another component / service. Only services can be injected into another component.

* OSGI Modules
* Module Structure: A JAR File with a Manifest
* It has one mandatory file: META-INF/MANIFEST.MF
Here are some of the most commonly used headers:
* Bundle-Name: User friendly name of the module.
* Bundle-SymbolicName: Globally unique identifier for the module. Java package conventions (e.g., com.liferay.journal.api) are commonly used.
* Bundle-Version: Version of the module.
* Export-Package: Packages from this module to make accessible to other modules.
* Import-Package: Packages this module requires that other modules provide.
* Bundle-ActivationPolicy: lazy
* Modules are activated eagerly by default.
* If a module specifies a lazy activation policy, as shown in the manifest header below, it’s activated only after another module requests one of its classes

Building Modules with Bnd:
* most common way to build modules is with a little tool called Bnd simplifies generating manifest metadata.
* developers use Bnd to generate MANIFEST.MF file instead of manually creating it.
* it automatically transverses a module’s code to identify external classes the module uses and adds them to the manifest’s list of packages to import.
* generates the manifest based on a file called bnd.bnd in the project root.
*  main difference with MANIFEST file is that the bnd.bnd file doesn’t specify an Import-Package header.


LEVERAGING DEPENDENCIES:
* using an OSGi manifest, a module declares the Java packages it consumes and shares. 
