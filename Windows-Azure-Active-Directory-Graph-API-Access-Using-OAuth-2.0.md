#Windows Azure Active Directory Graph API using OAuth2 with node.js

This walkthrough shows you how to create a node.js application that can access the Graph API of Windows Azure AD.

You can run this walkthrough on any operating system that runs Node and you can add its features to Node apps that are integrated with Windows Azure AD using WS-Federation or the SAML-P protocol.


## Pre-Requisites 

This Walkthough requires that you've previously completed either of the two previous walk-throughs:

* [Windows Azure Active Directory WebSSO with node.js using WS-Federation](../wiki/Windows-Azure-Active-Directory-WebSSO-using-WS-Federation-with-passport.js) 
* [Windows Azure Active Directory WebSSO with node.js using SAML-P](../wiki/Windows-Azure-Active-Directory-WebSSO-using-SAMLP-with-passport.js) 

The product of these walkthroughs is a working app.js file that is integrated with Windows Azure AD. You'll need that app as a starting point for this walkthrough.

## About Node.js Modules

We will be using Node.js modules in this walkthrough. Modules are loadable JavaScript packages that provide specific functionality for your application. You usually install modules by using the Node.js NPM command-line tool in the NPM installation directory, but some modules, such as the HTTP module, are included the core Node.js package.
Installed modules are saved in the node_modules directory at the root of your Node.js installation directory. Each module in the node_modules directory maintains its own node_modules directory that contains any modules that it depends on, and each required module has a node_modules directory. This recursive directory structure represents the dependency chain. 


This dependency chain structure results in a larger application footprint, but it guarantees that all dependencies are met and that the version of the modules used in development will also be used in production. This makes the production app behavior more predictable and prevents versioning problems that might affect users.

## Authentication and Accessing the Graph API

The single sign-on experience remains the same after you add Graph API access to  your app.

After a successful user authentication, the application starts the process of calling the Graph API by requesting a token from a Windows Azure AD authentication endpoint. Then, the app uses the token in a subsequent Graph API calls, such as a call to get all users from the tenant. The application can then display a list of users with the user's display names and user principal names.


This flow is shown in the following diagram.

![Alt text](http://i.msdn.microsoft.com/dynimg/IC654265.png)

## Application Authentication and Authorization for the Graph API

In this walkthrough, we will use the OAuth 2.0 client credential flow to authenticate the application.
 
To access the Graph API endpoint, the application needs a valid token from the Windows Azure AD Authentication endpoint. It gets the token by presenting application credentials (client ID and secret). If the credentials are validated, Windows Azure AD returns a signed token to the application. 


Now, the application can include the token in the authorization header of its calls to the Graph API. The Graph API service validates the token against the incoming request, and if it passes, Graph API runs an authorization check.

The application is authorization by the Graph API and its underlying Role Based Access Control (RBAC) service. The app's calls to the Graph API are limited by the app's permissions. Graph API returns data to the application only if it passes both authentication and authorization checks.

## Configuring Application Authentication and Authorization for the Graph API

Each application’s authentication and authorization configuration is stored in Windows Azure AD using a Service Principal object in the tenant's directory. This is similar to the way that users are represented in Active Directory -- that is, by User Principal objects stored in each tenant's Active Directory. And, just like a User Principal object has properties for the user's unique identities, credentials and permissions, the Service Principal object stores the application's unique identity, credential, and permissions.

The Service Principal object for an application has a unique ID and secret, which are used for authentication. Authorization is managed by adding the application’s Service Principal to a role that has the required permissions.

 
Tenant administrators (global administrators and co-administrators) can use the Windows Azure Management Portal or Windows PowerShell to create application service principals and add them to roles.


In the WS-Federation and  SAML-P single sign-on walkthroughs, you used the application configuration settings in the Windows Azure Management Portal to authorize the Node application to provide single sign-on services. In this walkthrough, you will update the application configuration to give the app permission to authenticate to the Graph API and the authorization to query it.


Here are the steps in this process:

* Authorization: configure your app permissions to allow read/write access to the directory.

* Authentication: get an Application Key, which is your application’s password and used to authenticate your application to the Graph API.

### Step 1: Configure your Windows Azure AD tenant for OAuth2 Access

#### Authorization – Give the Application to Allow for Read and Write Permissions

Log in to the Windows Azure Active Directory Management Portal and find the sample application you created in the single sign-on walkthrough.


![Alt text](http://i.msdn.microsoft.com/dynimg/IC653678.png)


Click MANAGE ACCESS and then click Change the directory access for this app.


![Alt text](http://i.msdn.microsoft.com/dynimg/IC654266.png)


On the next screen, select the radio button next to SINGLE SIGN-ON, READ DIRECTORY DATA, then check button in the bottom right-hand corner of the screen to save your changes.

![Alt text](http://i.msdn.microsoft.com/dynimg/IC654267.png)


#### Authentication – Configure the Application Key
From the main application page, expand Enable your app to read or write directory data, then under the CREATE A KEY section, select the Configure key option.


![Alt text](http://i.msdn.microsoft.com/dynimg/IC654268.png)


Next on the Properties page, under the Keys section, add a key by selecting the key’s lifespan (default 1 year), and then select Save at the bottom of the screen. This will generate a key value that is your application’s password and will used in the application configuration.

**WARNING**

Copy the key value and store it in a secure place for future reference. The key value is displayed when you create the key, but it is removed from the display and cannot be retrieved later. Also, your application can have multiple keys –- for example, you might want one (or more) for testing and one for production.


![Alt text](http://i.msdn.microsoft.com/dynimg/IC654269.png)

At this point you have a Client ID (Application ID), an application key (the key value) and have configured read and write permissions for the application.

**NOTE**

In this walkthrough we are using the key values as a password to authenticate the application. in OAuth 2.0 terms, are using the client credentials grant flow, where grant_type=client_credentials.


### Step 2: Download Auth0's OAuth Library for Node.js




From the command-line, change directories to the azuread directory you previously created.

Enter the following command to install the Auth0's OAuth Library

`npm install node-waad`

The output of the command should appear similar to the following:

	node-waad@1.1.1 node_modules/node-waad
	├── xtend@1.0.3
	├── jwt-simple@0.1.0
	├── async@0.1.22
	├── request@2.11.4
	└── moment@1.7.2
	

### Step 3: Add library reference to node-aad in to your app.js file

	, waad = require('node-waad')
	
Your app.js file at the top should look something like this:

	```javascript
	/**
	* Module dependencies.
	*/
	
	var express = require('express')
	, routes = require('./routes')
	, user = require('./routes/user')
	, http = require('http')
	, path = require('path')
	, fs = require('fs')
	, util = require('util')
	, passport = require('passport')
	, wsfedsaml2 = require('passport-azure-ad').WsfedStrategy // This gives you WebSSO capability for Azure AD
	, engine = require('ejs-locals')
	, var waad = require('node-waad');
	```
	
***NOTE***

In the previous walkthrough you added a semi-colon ";" to the end of the wsfedsaml2 or saml declaration. It is imporatant that you remove this semi-colon and instead add a comma "," as demonstrated above while adding the semi-colon ";" to the end of the last statement. This is the way JavaScript knows to either continue to load the next line as part of the `var` statement or if it should stop parsing the line. This will lead to an error if you do not do this step.

### Step 4: Add configuration information to the app.js file

In this step, we'll add the configuration data for Graph API access. Begin with this definition. Then, we'll enter the parameter values.

Paste the following code into your app.js file after the `environment` section:

	var graphConfig = {
	tenant: 'xxxxxx.onmicrosoft.com',
	clientid: 'xxxxxxxx-xxxxx-xxxxx-xxxx-xxxxxxxxx',
	clientsecret: 'xxxxxxxxxxxxxxxxxxxxxMg='
	};

Now, fill in the parameter values:

**tenant:** Enter the domain for your subscription, such as contoso.onmicrosoft.com.

**clientid:** Enter the Client ID GUID of your app. 

In the Windows Azure Management Portal, click **Active Directory**, click your tenant, click **Integrated Apps**, click your app, and click **Configure**. The Client ID is on this app configuration page.

***clientsecret:*** Enter the value of the key for the app. You can create the key on the Configure page for the app. The value appears only when you first save the key. Enter the saved value.

In the Windows Azure Management Portal, click **Active Directory**, click your tenant, click **Integrated Apps**, click your app, and click **Configure**. The Keys are on this app configuration page.

Your app.js file at the top should look something like this:

	var graphConfig = {
	tenant: 'graphDir1.onMicrosoft.com',
	clientid: 'b3b1fc59-84b8-4400-a715-ea8a7e40f4fe',
	clientsecret: 'FStnXT1QON84B5o38aEmFdlNhEnYtzJ91Gg/JH/Jxiw='
	};



### Step 5: Add a query method to the app.js file

Here we will use the `node-waad` module to query the Graph API. 

Add the following two pieces of code to app.js at the bottom of the file. 

First, add the doWaad function which gets a JSON web token (JWT). It uses the values in config as parameter values. 

	var doWaad = function(res, user) {
		if(graphClient === null) {
    	waad.getGraphClientWithClientCredentials2(graphConfig.tenant, graphConfig.clientid, graphConfig.clientsecret, function(err, client) {
      	if(err) {
        	res.end('waad.getGraphClientWithClientCredentials2 error:' + err + '\n');
      	} else {
        	graphClient = client;
        	graphQuery(res, user);
      	}
    	});
	} else {
    graphQuery(res, user);
	}
	};


Next, add the query function. The query function creates a graph client that queries the Graph for all users in the Windows Azure AD tenant. It uses the JWT token that doWaad returns.

	var graphQuery = function(res, user, token) {
	graphClient.getUsers(function(err, result) {
    	if(err) {
      	res.end('GraphClient.getUsers error:' + err + '\n');
    	} else {
      	res.render('index', { user: user, data: JSON.stringify(result) });
    	}
    	// get user properties (user.DisplayName, user.Mail, etc.)
		});
	};


    
### Step 6: Add Account Route to the app.js file
 
 
Now that we have code to request an OAuth2 token and use it to call the Graph, we can do something useful with it. 


Add a route that invokes doWaad if the "/account" route is called in a browser. You can add this after all the other routes in your app.js file:

	app.get('/account', ensureAuthenticated, function(req, res){
	res.render('account', { user:req.user });
	});
	
	
### Step 7: Modify an index.ejs file

Finally, we will add a quick section of index.ejs to dump the query we passed in to graphQuery. We simply call `data` in the index.ejs for the full list of users in the Active Directory tenant.

Change your directory to **azuread/views** and update your `index.ejs` file to look like the following:

	<% layout('layout') -%>
	<% if (!user) { %>
	<h2>Welcome! Please log in.</h2>
	<% } else { %>
	<h2>Hello, <%= user.givenName %>.</h2>
	<h4>Graph API Users List</h4>
	<%= data %>
	<% } %>		
	
### Step 8: Run the application locally

To test the application on your local machine, perform the following steps:

From the command-line, change directories to the **azuread** directory.

Use the following command to launch the application locally:

`node app.js`

Open a web browser and navigate to http://127.0.0.1:3000

Once you are logged in, you will see all the users of your Azure AD tenant!

