# Quick Start Guide

## Installation

Download Visual Studio installer package from: https://github.com/Sqline/Sqline

Run the installer and check that Sqline has been added to Tools -> Extensions and Updates

![](http://sqline.net/wiki/extensions.png)

Sqline currently requires .NET 4.5 and Visual Studio 2013 (probably supports older versions as well, but is untested)

## How to use

Start by adding a new Sqline project

![](http://sqline.net/wiki/newproject.png)

Add the Client Framework "Sqline.ClientFramework" to your solution and reference the project from your new DataAccess project.

Edit the root Sqline.config file and setup the connection string to your DB.

![](http://sqline.net/wiki/solutionexplorer.png)

