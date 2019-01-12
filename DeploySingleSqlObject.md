This plugin helps you to deploy changes of only one SQL object currently opened in Visual Studio. This is especially helpful when you are developing only one object (eg. stored procedure) and your database project is too large so complete deployment of any change take several minutes. This plugin simply drops and recreates the object on defined SQL server database. There are several limitations - it can deploy only functions, procedures or views.

!!!BEWARE that DeploySingleSqlObject does not preserve permissions or extended properties!!! It drops the target object (which causes also drop of permissions, extended properties) and than creates the object again.

# How to use it

You can use the plugin easily by opening code of procedure (function, view) in Visual Studio. Than you have to add the toolbar Data Tools Utils (only first time use)
![](https://github.com/HonzaSob/DataToolsUtils/wiki/images/DeploySingleSqlObject/1.jpg)

Than you have to click on DeploySingleSqlObject icon on DataToolsUtils toolbar in VisualStudio. 

![](https://github.com/HonzaSob/DataToolsUtils/wiki/images/DeploySingleSqlObject/2.jpg)



You need to pick correct database connection in next dialog window. If you need to add a new connection, you can do that in standard connection window. Connections will be stored in plugin memory.

![](https://github.com/HonzaSob/DataToolsUtils/wiki/images/DeploySingleSqlObject/3.jpg)


![](https://github.com/HonzaSob/DataToolsUtils/wiki/images/DeploySingleSqlObject/4.jpg)



Clicking OK will deploy the object. Results of deployment or any error messages will be displayed in DeploySingleSqlObject Output pane.

![](https://github.com/HonzaSob/DataToolsUtils/wiki/images/DeploySingleSqlObject/5.jpg)