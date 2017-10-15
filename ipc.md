IPC : 

* Session Attributes

* 2 portlets has to be deployed as part of same application war
* Not good for sending Huge Data.
* session.setAttribute("foodType",foodType, PortletSession.APPLICATION_SCOPE);

Liferay Releated:
* In Liferay you can use portlet session for 2 portlets deployed as different applications.
* need to add <private-session-attributes>false - default is true in liferay-portlet.xml.


Render Parameters:
* Request parametes recieved in the render method are referred as render parameters.
* private Render parameters - aren't visible to other portlets.
* public render parameters - are visible to other portlets on the same page.

* Public Render Parameters:

* are available to all portlets in the same or different portlet applications.
* are available in all life cycle methods of other portlets.
* in both sender and reciever portlets need to define public render parameters in portlet.xml.
* <supportetd-public-render-parameter> 
*<public-render-parameter> - qname and indenfier in both sender and reciever portlets.
* using public render paraments can only share Sting or Stirng[] values.
* in websphere portelts can access public render parameters on different portal pages. where as in lifeary public render parameters are available on the same page.
* default scope for all public parameters is the global scope in websphere. This means that all public parameters with the same global name are shared by all portlets across all pages.
* The parameter sharing scope for a page is controlled by a page parameter param.sharing.scope.
* If you want to prevent all render parameters used on a given page from being shared with other pages, you can set the parameter param.sharing.scope to the reserved value ibm.portal.sharing.scope.page.
* You can remove public render parameters using removePublicRenderParameter method of the ActionResponse or EventResponse Object.

* Event Mechanism
* Events based IPC was introduced in JSR 286 or we can say in Portlet 2.0.
* define <supported-publishing-event> in  along with qualifier and payload in sender portlet portlet.xml
* define <supported-processing-event> in reciever portlet.xml
* in reciever portlet must implemetn Eventportlet interface.Overifde ProcessEvent method 
@ProcessEvent(qname = "{http://aditya/events}foodType")
	public void receiveFoodType(EventRequest request, EventResponse response) {
	Event event = request.getEvent();
	String foodType  = (String) event.getValue();  
	request.setAttribute("foodType", foodType);  
