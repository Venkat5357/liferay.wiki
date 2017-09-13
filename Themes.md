Liferay theme:-

-init_custom.vm file to hold custom variables

$serviceLocator.findService is used to load services (service folder classes service.jar) into theme velocity template.
$utilLocator.findUtil() is used to load util classes (util package classes in service.jar) into liferay theme velocity template.

theme.runtime("test_war_testportlet") - embed a portlet in theme.

themeDisplay.getThemeSetting(“key”) - by using theme display object.

In Liferay theme, How to serve theme static content from Apache ?
by setting virtual-path in liferay-look-and-feel.xml file

$processor.proceePortlet(“3”) - To embed a portlet in layout