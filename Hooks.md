

Liferay Hooks:

*  used to customize liferay portal .Hooks are hot deployable plugins so when we modify we need not to restart server to apply changes in the portal.
* using hooks we can modify jsps,language properties,portal properties,indexer post processors,Event actions,existing services.
* add entry in the liferay-hook.xml to each type of hook.

Liferay events:

Application Startup and shutdown events. (application.startup.events)
Login Event:
login.events.pre - called before login.
login.events.post - called After login.
logout.events.pre - before logout
logout.events.post - after logout
Service Events (servlet.service.events.pre, servlet.service.events.post)

* Create a class that extend com.liferay.portal.kernel.events.Action or SimpleAction and override run() method.
com.liferay.portal.kernel.events.Action or SimpleAction are abstract methods.

Post Processor Indexer Hooks:
* allows plugin hook developers to modify their search, index, and query capabilities.
* If we want to modify any one of the indexers  then we can implement Indexer Hook
*  CustomPostIndexer   must extends BaseIndexerPostProcessor class.
* add login in postProcessDocument method 


Service Hooks:
* Liferay generates dummy wrapper classes for all its services.
* ex:  create a class that extends BlogsEntryLocalServiceWrapper 
* define the service type and service-implementation in liferay-hook.xml

Struts Actions Hooks:
There are two interfaces
com.liferay.portal.kernel.struts.StrutsAction - used for regular portal struts actions like /c/portal/update_password.
com.liferay.portal.kernel.struts.StrutsPortletAction - used for action within portlet.

* define custom struts actions in liferay-hook.xml(struts-action-path , struts-action-impl).
* create custom struts action class that extends BaseStrutsAction  or BaseStrutsPortletAction  and override execute or (processAction , render or serverResouce methods)