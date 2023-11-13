# Melee.gg
### Introduction
Melee.gg is designed to be a comprehensive solution for event organizers, making it easy to manage tournaments or leagues of any size for a variety of online games. Offering robust data storage and intuitive interfaces for organizers and players alike, Melee.gg simplifies the coordination of both online and in-person tournaments and leagues. The code for Melee.gg is owned and copyrighted by Keyrune Incorporated.

### Active Web Portals
Active websites can be found at the following links:
* [Melee.gg](https://melee.gg/) - Production site
* [app.dev.melee.gg](https://app.dev.melee.gg/) - Development site

### Technologies
Melee.gg utilizes the following technologies:

* ASP.net MVC - C# based server
* MariaDB - database solution
* NHibernate - .NET object-relational mapper (ORM)
* Bootstrap - UI framework
* jQuery - JS framework
* SignalR - messaging service
* DataTables - HTML tables plug-in
* mustache.js - HTML templating
* Moment.js - Parsing, manipulating, and formatting dates and times.
* FontAwesome - Icon font and CSS toolkit
* Redis - Data store and caching system
* Docker - Running apps in containers
* i18N - .NET library written in C# to enable simple internationalization




### Getting Started

> 📌 Starting with Melee.gg involves a straightforward local-deploy process:

#### Pre-requisites
* Visual Studio 
* [.NET framework 4.8](https://hub.docker.com/_/redis)
* [Docker](https://www.docker.com/products/docker-desktop/) with a [Redis Image](https://hub.docker.com/_/redis) 
* [XAMPP](https://www.apachefriends.org/download.html) 
* GIT


#### Instructions

<ol>
<li> Clone the Melee.gg repository to a local folder and open the project with Visual Studio. 
</li>
<br>

```
gh repo clone Keyrune-Incorporated/Melee.gg
```
<br>

<li>Rebuild all packages from the nugget package manager. <br></li>
<br>

``` 
Update-Package -reinstall 
```
<br>

<li>Move the i18N.postbuild.exe file to the bin folder if the package manager doesn’t move it automatically.</li>
<li>Build solution. It should compile correctly (ctrl + shift + b)</li>
<li>Make sure all xampp dependencies were installed correctly by opening XAMPP and checking the console for potential errors.</li>
<li>From XAMPP: Initiate an Apache and MariaDB or MySQL server on your local machine.</li>
<li>Make sure the MySQL service is running in the 3306 port number. (default port)</li>
<li>On XAMPP: Open MySql admin and check it is running correctly. (it should open phpmyadmin on your local browser)</li>
<li>Rename the file: <b>mockConfig.Config</b> by removing mock to end up with the file name <b>Config.Config.</b> (this file can be located in the root of the solution)  </li>
<li>Open Config.Config file and note the database connection details. Make sure that your MySQL database has a user account that corresponds to these details. </li>
<li>From phpmyadmin create a database named rivals.</li>
<li>Check your Config.Config file has the following parameters:</li>
<br>

```XML
<add key="DatabaseHost-Debug" value="127.0.0.1" />
<add key="DatabaseUsername-Debug" value="root" />
<add key="DatabasePassword-Debug" value="" />
<add key="DatabaseName" value="rivals" />
<add key="DestructiveRebuild" value="false" />
```
<br>

<li>Run the docker redis image and make sure the following line on your Config.Config file is correct and corresponds to your local redis ip & port:  </li>
<br>

```XML
<add key="CacheConnectionString" value="127.0.0.1:6379" />
```
<br>
<li>Go to the following file on the solution: <b>Services/NHibernateService.cs </b> and modify the line 99 from:</li>
<br>

```C#
if (rebuildDatabase) new SchemaExport(cfg).Create(true, true);
```
to
```C#
if (true) new SchemaExport(cfg).Create(true, true);
```
<br>

> 📌 By doing this NHibernate will take the model and export it to the DB when the app runs


<br>

<li>Run the app in debug mode and stop it once startup is successful. Then make sure all the tables were created correctly by NHibernate  in mysql. </li>
<li>If everything went fine revert the changes made on <b>Step 14</b> at line 99 of <b>Services/NHibernateService.cs</b>. </li>
<li>Run the SQL code found in the <b>create_views.sql file</b>. Some of the views in this file may need to be updated to match your current database schema. </li>
<li>(Optional) For utilizing additional services, create API accounts with Twitch, Twilio, and SendGrid, and include these details in Config.Config.</li>
<br>

### Your local instance should now be ready for development. 🚀

### Contributions
Contributions should be submitted as separate branches with Pull Requests. Direct any questions to Flatts. If you wish to join the development Slack channel, please send an email request to Flatts.



