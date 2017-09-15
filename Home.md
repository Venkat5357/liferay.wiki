Welcome to the liferay wiki!

 Portlet Name space - Portlet namespace is portlet Id and p_p_id parameters also contains portlet namespace
 what is p_p_lifecycle - 0 means renderPhase , 1 means action phase , 2 means serve resource phase.
 p_p_state is  window state of portlet and will be one of normal, maximized and minimized
 
 portlet modes - view,edit and help  - defined in portlet.xml 
 liferay portlet modes - about,config,edit_defaults,edit_guest,preview and print.
 
 window states : - minimized,maximized,normal
 liferay window states :Exclusive and popup
 
 <portlet:defineObject> - provides following variables like renderRequest and renderResponse,actionRequest and Response,eventRequest and Response,resourceRequest and Response
portletConfig,portletSession,portletSessionScope,portletPreference,portletPreferencesValue
 
 <liferaytheme:defineObject>themeDisplay,company,user,realUser,contact
layout,layouts,plid,layoutType,Portlet,portletGroupId,permissionChecker,locale,timeZone,theme,colorScheme,portletDisplay

Add portlet to control panel - add control-panel-entry-category and  control-panel-entry-weight - The higher the number, the lower in the list your portlet will appear within that category  in liferay-portlet.xml 

in liferay-portlet.xml set instanceable = true
Instanceable :- If Portlet is instanceable then we can add the portlet more than once on same page.

in liferay-portlet.xml set instanceable = true
Non-Instanceable :-  If Portlet is non-instanceable then we can add the portlet only once on a page.

<expiration-cache> 
<cache-scope>private</cache-scope> - private’ means that the portlet content is cached on an individual user basis.

Liferay Friendly URL : -
* Liferay generates lengthy URL’s for render,action,resource which looks clumsy and not readable.

Configure FriendlyURL :-

* create routes.xml
* Update liferay-portlet.xml with Friendly URL configuration  with below attributes.(friendly-url-mapper-class, friendly-url-mapping and friendly-url-routes )



live.users.enabled= true - to track live users in liferay