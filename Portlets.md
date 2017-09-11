**Portlet phases:**

init() - called when portlet is deployed and instantiated by portlet container.
render() - called to render the content. Represent Render phase.
processAction() - called when any action performed.
serveResource() - called when any resource is served with resource URL.
processEvent() -  called when any event is triggered.
destroy() - called when portlet is un-deployed by portlet container.

**PortletContext:- **

* similar to servletConext and is used to get <context-param> values declared in web.xml.
* you can get context param as getPortletContext().getInitParameter("ContextParam")
* PortletContext scope is application wide.
* any attributes set to portletContext, that would be available to all the portlets in that portlet application.

**PortletConfig:- **

*similar to ServletConfig and is used to get init parameters declared in portlet.xml.
* portletConfig data is attached to a portlet and has a scope to the portlet only.
Code sample:
to get portlet init parameters....
public void init(PortletConfig portletConfig) throws PortletException{ 
super.init(portletConfig); 
portletConfig.getInitParameter("<paramName>"); 