# Quick Start Guide

## Installation

Download Visual Studio installer package from: https://github.com/Sqline/Sqline

Run the installer and check that Sqline has been added to Tools -> Extensions and Updates

![](http://sqline.net/wiki/extensions.png)

Sqline currently requires .NET 4.5 and Visual Studio 2013 (probably supports older versions as well, but is untested)

## How to use

1\. Start by adding a new Sqline project

![](http://sqline.net/wiki/newproject.png)

2\. Edit the root Sqline.config file and setup the connection string to your DB.
   Please note that Sqline only support Microsoft SQL Server at this point.

```xml
<sqline xmlns="http://sqline.net/schemas/config.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://sqline.net/schemas/config.xsd http://sqline.net/schemas/config.xsd">
  <configuration>
    <connectionstring value="Server=127.0.0.1;Database=MyProjectDB;User Id=sa;Password=verySecurePassword;" />
    <projecthandler namespace="ProjectName.DataAccess" name="DAHandler" />
    <viewitems namespace="ProjectName.DataAccess.ViewItems" prefix="" postfix="">
    </viewitems>
    <dataitems namespace="ProjectName.DataAccess.DataItems" />
    <methods namespace="ProjectName.DataAccess" timeout="30">
    </methods>
  </configuration>
</sqline>
```

3\. Build your solution and you should now see a DataItems.cs file in the root of your project. 
This file contains generated classes for common Insert, Update and Delete operations for all your tables.

4\. To create a database extract, add a new Sqline Item File: Add -> New Item -> Sqline Item File.

![](http://sqline.net/wiki/additem.png)

The added file contains a sample extract, modify to fit your scenario.
```xml
<?xml version="1.0" encoding="utf-8" ?>
<items xmlns="http://sqline.net/schemas/items.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://sqline.net/schemas/items.xsd http://sqline.net/schemas/items.xsd">
	
	<viewitem name="User">
		<field name="Name" type="nvarchar" />
		<field name="Email" type="nvarchar" />
		
		<method name="GetUsers">
			<sql>
				SELECT Name, Email FROM [User]
			</sql>
		</method>
	</viewitem>
	
</items>
```
For Intellisense and documentation for item files, make sure Visual Studio is configured to download schema files (for vs 2015): Text Editor -> XML -> Miscellaneous -> Automatically download DTDs and schemas