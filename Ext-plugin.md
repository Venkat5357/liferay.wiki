Ext Plugins : - 

* another way  to customize liferay and let you use internal APIs and even let you overwrite Liferay core files.
* Ext plugins aren’t hot deployable.to deploy an ext plugin  you must restart your server.

When to use Ext plugins:-
* override any class inside Liferay (classes inside portal-iml.jar or portal-util.jar).
* modify Liferay's core portlet's desciptors and configurations (like portelt.xml, liferay-portlet.xml
* To specify custom classes as portal property values.
* to provide custom implementations for any Liferay beans declared in Liferay’s Spring file.
* To add JSPs referenced from portal properties that can only be changed from an Ext plugin.
* To Overwrite a class (not recommended unless you have no other choice).

Ext- Projet Structure :-

* ext-impl/src: Contains the portal-ext.properties configuration file, custom implementation classes, and classes that override core classes from portal-impl.jar.
* ext-lib/global: Contains libraries to be copied to the application server’s global classloader upon deployment of the Ext plugin.
* ext-lib/portal: Contains libraries to be copied inside Liferay’s main application. These libraries are usually necessary because they’re invoked from classes you add in ext-impl/src
ext-service/src: Contains classes that should be available to other plugins. In advanced scenarios, this folder can be used to hold classes that overwrite classes from portal-service.jar. Service Builder puts services’ interfaces here
ext-web/docroot: Contains the web application’s configuration files, including WEB-INF/struts-config-ext.xml, which allows you to customize Liferay’s core struts classes. Note that hooks are recommended for customizing a struts action. Any JSPs that you’re customizing also belong here
ext-util-bridges, ext-util-java and ext-util-taglib: These folders are needed only in scenarios where you need to customize classes of these Liferay libraries.
docroot/WEB-INF/liferay-plugin-package.properties: Contains plugin-specific properties, including the plugin’s display name, version, author, and license type.