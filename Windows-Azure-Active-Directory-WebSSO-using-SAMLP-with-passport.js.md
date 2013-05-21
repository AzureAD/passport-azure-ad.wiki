#Windows Azure Active Directory WebSSO with node.js using SAML-P

This walkthrough shows you how to create a Node application that implements Windows Azure web single sign-on (WebSSO) authentication using SAML-P protocol. You can run this walkthrough on any operating system that runs Node. If you'd rather use the WS-Federation protocol for WebSSO, see the [Use WS-Federation to Implement Windows Azure AD WebSSO in Passport.js](https://github.com/MSOpenTech/passport-azure-ad/wiki/Windows-Azure-Active-Directory-WebSSO-using-WS-Federation-with-passport.js) walkthrough.

## About Node.js Modules

We will be using Node.js modules in this walkthrough. Modules are loadable JavaScript packages that provide specific functionality for your application. You usually install modules by using the Node.js NPM command-line tool in the NPM installation directory, but some modules, such as the HTTP module, are included the core Node.js package.
Installed modules are saved in the node_modules directory at the root of your Node.js installation directory. Each module in the node_modules directory maintains its own node_modules directory that contains any modules that it depends on, and each required module has a node_modules directory. This recursive directory structure represents the dependency chain.


This dependency chain structure results in a larger application footprint, but it guarantees that all dependencies are met and that the version of the modules used in development will also be used in production. This makes the production app behavior more predictable and prevents versioning problems that might affect users. 

### Step 1: Register a Windows Azure AD Tenant

To use this sample you will need a Windows Azure Active Directory Tenant. If you're not sure what a tenant is or how you would get one, see  [What is a Windows Azure AD tenant](http://technet.microsoft.com/library/jj573650.aspx)? and [Sign up for Windows Azure as an organization](http://www.windowsazure.com/en-us/manage/services/identity/organizational-account/) to get you started with using Windows Azure AD.

### Step 2: Add A Service Principal to your Tenant

After you get your Windows Azure AD tenant, you will need to add this sample as an pplication to your tenant so that this application can access your tenant information.  In order to do this, we recommend you read: [Learn how to register and integrate an application with Windows Azure AD](http://msdn.microsoft.com/en-us/library/windowsazure/dn151122.aspx) and [Adding, Updating, and Removing an App](http://msdn.microsoft.com/en-us/library/windowsazure/dn132599.aspx). 

**NOTE:** When registering your application using the above walkthrough, specify a APP URL of `http://localhost:3000/login/callback` during the registration process. This sample application relies on that endpoint for the authentication callback from Windows Azure AD.

### Step 3: Download node.js for your platform
To successfully use this sample, you must have a working installation of Node.js.

Install Node.js from [http://nodejs.org](http://nodejs.org). 

### Step 4: Create A Sample Website using Express

We will be using Express to build our web application. Express is a minimal and flexible Node.js web application framework that has a robust set of features for building single and multi-page apps and hybrid web applications. 

#### Install express and generate scaffolding

From the command-line, change directories to the azuread directory. If the **azuread** directory does not exist, create it.

`cd azuread - or- mkdir azuread; cd azuread`

Type the following command:

`npm install express@3.1.0 -g`

This command installs Express. The -g (global) parameter installs Express globally, instead of locally so that we can access the Express command to generate web site scaffolding without having to type the full path.

##### DID YOU GET AN ERROR?

When using the '-g' parameter on some operating systems, you may receive an error of Error: EPERM, chmod '/usr/local/bin/express' and a request to try running the account as an administrator. If this occurs, use the sudo command to run npm at a higher privilege level.

The output of this command should appear similar to the following:

	express@3.2.0 /usr/local/lib/node_modules/express
	├── methods@0.0.1
	├── fresh@0.1.0
	├── cookie-signature@1.0.1
	├── range-parser@0.0.4
	├── buffer-crc32@0.2.1
	├── cookie@0.0.5
	├── debug@0.7.2
	├── commander@0.6.1
	├── mkdirp@0.3.5
	├── send@0.1.0 (mime@1.2.6)
	└── connect@2.7.6 (pause@0.0.1, bytes@0.2.0, buffer-crc32@0.1.1, formidable@1.0.11, qs@0.5.1)


#####NOTE

The '-g' parameter used when installing the express module installs it globally. This is done so that we can access the express command to generate web site scaffolding without having to type in additional path information.

To create the scaffolding for the application, use the Express command:

`express`

The output of this command should appear similar to the following:

	create : .
    	create : ./package.json
    	create : ./app.js
    	create : ./public
    	create : ./public/javascripts
    	create : ./public/images
    	create : ./public/stylesheets/style.css
    	create : ./routes
    	create : ./routes/index.js
    	create : ./views
    	create : ./views/layout.jade
    	create : ./views/index.jade

Type the following command to install the modules that Express depends on:
    
    `cd . && npm install`
    

The output of this command should appear similar to the following:

	express@3.2.0 node_modules/express
	├── methods@0.0.1
	├── fresh@0.1.0
	├── range-parser@0.0.4
	├── cookie-signature@1.0.1
	├── buffer-crc32@0.2.1
	├── cookie@0.0.5
	├── debug@0.7.2
	├── commander@0.6.1
	├── mkdirp@0.3.5
	├── send@0.1.0 (mime@1.2.6)
	└── connect@2.7.6 (pause@0.0.1, bytes@0.2.0, buffer-crc32@0.1.1, formidable@1.0.11, qs@0.5.1)

	jade@0.30.0 node_modules/jade
	├── character-parser@1.0.1
	├── mkdirp@0.3.5
	├── commander@1.1.1 (keypress@0.1.0)
	├── monocle@0.1.46 (readdirp@0.2.4)
	└── transformers@2.0.1 (promise@2.0.0, css@1.0.8, uglify-js@2.2.5)


After this command completes, you should have several new directories and files in the **azuread** directory, including node_modules.

#####NOTE

The package.json file is one of the files created by the express command. This file contains a list of additional modules that are required for an Express application. Later, when you deploy this application to a Windows Azure Web Site or other node.js hosting environment, this file will be used to determine which modules need to be installed to support your application.


###Install additional modules

Next, we'll install the remaining required modules.


From the command-line, change directories to the **azuread** folder if not already there:

`cd azuread`


Enter the following commands to install the following modules in your node_modules directory:


* `npm install xml-crypto@0.0.x`
* `npm install xml2js@0.2.6`
* `npm install xmldom@0.1.x`
* `npm install async@0.2.7`
* `npm install request@2.16.6`
* `npm install underscore@1.4.4`
* `npm install ejs`
* `npm install ejs-locals@1.0.2`
* `npm install grunt-contrib-jshint@0.1.1`
* `npm install grunt-contrib-nodeunit@0.1.2`
* `npm install grunt-contrib-watch@0.2.0`
* `npm install grunt@0.4.1`
* `npm install xtend@2.0.3`
* `npm update` 



This installs all of the default modules that our example needs.


### Step 5: Install Passport.js in to your Web application

[Passport](http://passportjs.org/) is authentication middleware for Node.js. Extremely flexible and modular, Passport can be unobtrusively dropped in to any Express-based web application. A comprehensive set of strategies support authentication using a username and password, Facebook, Twitter, and more. We have developed a strategy for Windows Azure Active Directory. We will install this module and then add the Windows Azure Active Directory strategy plug-in.

From the command-line, change directories to the azuread directory. 

Enter the following command to install passport.js

`npm install passport@0.1.x`

The output of the commadn should appear similar to the following:

	passport@0.1.17 node_modules\passport
	├── pause@0.0.1
	└── pkginfo@0.2.3

### Step 6: Install Windows Azure Active Directory Passport.js Plug-In

Finally, we will add the SAML-P strategy, using passport-azure-ad, a WS-Federation/SAML-P protocol and SAML2 token authentication provider for  [Passport](http://passportjs.org/).

From the command-line, change directories to the **azuread** directory. 

Type the following command to install Passport.js passport-azure-ad module:

`npm install passport-azure-ad`

The output of the commamd should appear similar to the following:

	ms-passport-wsfed-saml2@0.3.8 node_modules\passport-azure-ad  
	├── xtend@2.0.3 
	├── xml-crypto@0.0.9
	├── xmldom@0.1.13 
	└── xml2js@0.1.14 (sax@0.5.2) 
    
    
## Add WebSSO to your Web Application

In this section, you will extend the basic application that the Express command created by adding a custom index.js file that contains the model for your tasks. You will also change the existing app.js file to invoke passport.js and use the `SamlStrategy` strategy.

### Step 1: Modify app.js to load Passport.js modules

In your **azuread**  you should see the following contents:

    	./package.json
    	./app.js
    	./public
    	./public/javascripts
    	./public/images
    	./public/stylesheets/style.css
    	./routes
    	./routes/index.js
    	./views
    	./views/layout.jade
    	./views/index.jade

Open the app.js file of your web application and add the following dependencies to the `var` section of your file. This is usually towards the top of your file. (Make sure that the semi-colon (;) appears only after the last dependency.)

	```javascript
	, fs = require('fs')
	, util = require('util')
	, passport = require('passport')
	, SamlStrategy = require('passport-azure-ad').SamlStrategy // This gives you WebSSO capability for Azure AD
	, engine = require('ejs-locals'); 
	```
	
With the two new dependencies, your app.js file at the top should look something like this:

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
	, SamlStrategy = require('passport-azure-ad').SamlStrategy // This gives you WebSSO capability for Azure AD
	, engine = require('ejs-locals'); 
	```
	
As you can see, the passport and SamlStrategy variables were added. We also added an engine variable to allow for the use of ejs as the view engine.

### Step 2: Add variables to the app.js file

This code snippet passes the configuration parameters from your Windows Azure Active Directory Portal to Passport.js. You created these configuration values when you added a service principal to your tenant in **Step 2** of the first part of the walkthrough. We will explain what to put in the values of these parameters after you've copied the code.

Paste this code after your `module dependencies` code in your app.js file before app.configure():


	var config = {
		// required options
		identityMetadata: 'https://login.windows.net/GraphDir1.OnMicrosoft.com/federationmetadata/2007-06/federationmetadata.xml',
		loginCallback: 'http://localhost:3000/login/callback/',
		issuer: 'http://localhost:3000',  // this is the URI you entered for APP ID URI when configuring SSO for you app on Azure AAD

		// optional, but required to support SAML logout
		appUrl: 'http://localhost:3000',
		logoutCallback: 'http://localhost:3000/logout/callback/',
		privateCert: fs.readFileSync('./private.pem', 'utf-8'),
		publicCert: fs.readFileSync('./public.pem', 'utf-8'),

	};

    
After you've pasted this code in to your app.js file, go to the Windows Azure Management Portal. Find the following values and add them in your app.js file (replacing the defaults above) as appropriate:

**Required Values**

***IdentityMetadata:*** Enter the URL of the federation metadata document for your app or the thumbprint of the X.509 certificate in the federation metadata or both. If you enter both, the thumbprint takes precedence.

To find the federation metadata document URL in the Windows Azure Management Portal, click Active Directory, click Integrated Apps, and in the black menu bar at the bottom of the page, click View endpoints. Then, copy the value of the Federation Metadata Document.


***LoginCallback:*** Enter the physical address of your app. Windows Azure AD sends SAML authentication tokens for authenticated users to this URL. For this walkthrough, you should have used `http://localhost:3000/login/callback`. To find this value in the Windows Azure Management Portal, click Active Directory, click Integrated Apps, click your app, and click Configure. The App ID URI is at the bottom of the page in the Single Sign-On section. 

If you used a different **LoginCallback** when configuring your application in the previous steps, you can change it. See: [Updating an App](http://msdn.microsoft.com/en-us/library/windowsazure/dn132599.aspx#BKMK_Updating)


**issuer:** Enter the App ID URI of your application. To find this value in the Windows Azure Management Portal, click Active Directory, click Integrated Apps, click your app, and click Configure. The App ID URI is at the bottom of the page in the Single Sign-On section.  See: [Updating an App](http://msdn.microsoft.com/en-us/library/windowsazure/dn132599.aspx#BKMK_Updating)

**Optional Values for Sign-Out (Experimental)**

***AppUrl:*** Enter the App ID URI of your application. To find this value in the Windows Azure Management Portal, click Active Directory, click Integrated Apps, click your app, and click Configure. The App ID URI is at the bottom of the page in the Single Sign-On section.  See: [Updating an App](http://msdn.microsoft.com/en-us/library/windowsazure/dn132599.aspx#BKMK_Updating)

***LogoutCallback:*** Enter the physical address of your app. Windows Azure AD sends logout requests for authenticated users to this URL. For this walkthrough, you should have used `http://localhost:3000/logout/callback`. To find this value in the Windows Azure Management Portal, click Active Directory, click Integrated Apps, click your app, and click Configure. The App ID URI is at the bottom of the page in the Single Sign-On section. 

If you used a different **LogoutCallback** when configuring your application in the previous steps, you can change it. See: [Updating an App](http://msdn.microsoft.com/en-us/library/windowsazure/dn132599.aspx#BKMK_Updating)

***PrivateCert:***

***PublicCert:***

Once you finish, your app.js file contents should look something like the following, although your values will be different.:

	var config = {
		// required options
		identityMetadata: 'https://login.windows.net/GraphDir1.OnMicrosoft.com/federationmetadata/2007-06/federationmetadata.xml',
		loginCallback: 'http://localhost:3000/login/callback/',
		issuer: 'http://localhost:3000',  // this is the URI you entered for APP ID URI when configuring SSO for you app on Azure AAD

		// optional, but required to support SAML logout
		appUrl: 'http://localhost:3000',
		logoutCallback: 'http://localhost:3000/logout/callback/',
		privateCert: fs.readFileSync('./private.pem', 'utf-8'),
		publicCert: fs.readFileSync('./public.pem', 'utf-8'),

	};


### Step 3: Modify the environment variables for passport.js and to use ejs view engine

Open the app.js file of your web application and add the following in the `app.configure()` section of your file **before** the `app.use(app.router)` line. This is usually towards the top of your file.


	app.engine('ejs', engine);
	app.use(express.cookieParser('your secret here'));
	app.use(express.session({ secret: 'keyboard cat' }));
	app.use(passport.initialize());
	app.use(passport.session());

	
Next, modify the `view engine` environment available to use ejs instead of jade

	app.set('view engine', 'jade');
	
should be set to:

	app.set('view engine', 'ejs');
	
Your app.js should look like this:

	app.configure(function(){
		app.set('port', process.env.PORT || 3000);
		app.set('views', __dirname + '/views');
		app.set('view engine', 'ejs');
		app.use(express.favicon());
		app.use(express.logger('dev'));
		app.use(express.bodyParser());
		app.use(express.methodOverride());
		app.engine('ejs', engine);
		app.use(express.cookieParser('your secret here'));
		app.use(express.session({ secret: 'keyboard cat' }));
		app.use(passport.initialize());
		app.use(passport.session());
		app.use(app.router);
		app.use(express.static(path.join(__dirname, 'public')));
	});




### Step 4: Add routes to app.js your file to invoke **`passport-azure-ad`** strategy

Next, we need to add "routes" to our application in order for the URLs of our application to invoke the right code. In this code snippet we simply look for certain URL patterns and direct to the correct authentication strategy. 

The concepts of routes comes from the MVC design pattern and is discussed in detail here (using ASP.net as an example): [ASP.NET Routing](http://msdn.microsoft.com/en-us/library/cc668201.aspx)

#### 1. Remove the following default code that Express puts for your route:


	app.get('/', routes.index);
	app.get('/users', user.list);


#### 2. Then, replace it with the following code:

	

	// what to do when user first visits application
	
	app.get('/', function(req, res){
    	res.render('index', { user: req.user });
    });
	
	app.get('/login',
	passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
	function(req, res) {
    	res.redirect('/');
	});

	app.get('/logout/callback', function(req, res){
	console.log("logout get")
	});

	app.post('/logout/callback', function(req, res){
	console.log("logout post")
	});

	app.get('/logout', function(req, res){
	// We need to redirect the user to the SAML logout endpoint
	// use the saml Strategy to setup the parameters for the logout url
	saml.logout(req, function(err, url) {
    // clear the session cookies
    if(err) {
      res.redirect('/');
    } else {
      // TODO: There is currently a bug with the AAD SAML endpoint that will not redirect to our app. So it is disabled for now
      //res.redirect(url);
      res.redirect('/');
    }
	});
		req.logout();
	});

	app.get('/identity', function(req, res){
	// We need to redirect the user to the SAML logout endpoint
	// use the saml Strategy to setup the parameters for the logout url
	saml.identity(function(err, data) {
    // clear the session cookies
    if(err) {
      res.statusCode = 404;
      res.setHeader("Content-Type", "text/html");
      res.end(err.message);
    } else {
        res.writeHead(200, {'Content-Type': 'application/xml'});
        res.end(data);
    }
		});
	});
    

#### SIDEBAR: Understanding the code


	app.get('/login',
	passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
	function(req, res) {
    res.redirect('/');
    });

    
In this code snippet, the app.get() method takes any request that the web application receives from /login and then calls Passport.js to authenticate the user. It specifies that the 'saml' method should be used to authenticate the user. If authentication is successful, it sends the user to the default webpage, which is represented by " / " and, in this case, is index.js. 

If you'd like to dive in to Passport.js functionality, see http://passportjs.org/ or the Passport.js documentation on GitHub.

### Step 5: Add Account Route to the app.js file

Add a route that invokes a more detailed view of the logged in user if the "/account" route is called in a browser. You can add this after all the routes above in your app.js file:

	app.get('/account', ensureAuthenticated, function(req, res){
	res.render('account', { user:req.user });
	});



### Step 6: Provide the authentication callback 

In this step, you provide a route that corresponds to the `path` configuration parameter that's passed to the strategy. Insert this code after the routes that you added in the previous step.



    // what to do when Azure Active Directory sends us back a token
    
	app.post('/login/callback',
	passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
	function(req, res) {
    	res.redirect('/');
	});	

    
### Step 7: Add Some Helper Methods to app.js for persistent logins

We don't yet have any way of determining if the user is authenticated or needs to be redirected to the Windows Azure AD platform to sign in. So, we need to write some code that records the state when the user is logged in and provides a way to query that state. The following code provides that functionality for us.

**NOTE**: We will add findByEmail() method used by `deserializeUser()` later in the walkthrough.

Add the following to the end of your app.js file:


	// Simple route middleware to ensure user is authenticated.
	//   Use this route middleware on any resource that needs to be protected.  If
	//   the request is authenticated (typically via a persistent login session),
	//   the request will proceed.  Otherwise, the user will be redirected to the
	//   login page.
	
	function ensureAuthenticated(req, res, next) {
	if (req.isAuthenticated()) { return next(); }
	res.redirect('/login')
	}
	

	// Passport session setup.
	//   To support persistent login sessions, Passport needs to be able to
	//   serialize users into and deserialize users out of the session.  Typically,
	//   this will be as simple as storing the user ID when serializing, and finding
	//   the user by ID when deserializing.
	
	passport.serializeUser(function(user, done) {
	done(null, user.email);
	});
	
	passport.deserializeUser(function(id, done) {
	findByEmail(id, function (err, user) { // we will use FindByEmail later in the code
    done(err, user);
    });
    
    });

### Step 8: Add the code to invoke the Passport.js module

Finally, we add the code that does the work of calling the Passport.js module and doing some work. The work we choose to do is store the profile in the token returned by Windows Azure AD so that we can use it later to display to the signed in user.

	// Keep a reference to the saml Strategy as we will need it in /logout
	var saml = new SamlStrategy(config, function(profile, done) {
    	if (!profile.email) {
      		return done(new Error("No email found"), null);
    	}
    // asynchronous verification, for effect...
    process.nextTick(function () {
      findByEmail(profile.email, function(err, user) {
        if (err) {
          return done(err);
        }
        if (!user) {
          // "Auto-registration"
          users.push(profile);
          return done(null, profile);
        }
        return done(null, user);
      })
    });
	});

	// Save the Service Federation Metadata XML file to the app directory.
	// File is saved as federationmetadata.xml
	//
	// In order to run your app on localhost, you will need to upload this file to
	// a server. You will then have to update the Federation Metadata URL in the SSO
	// settings portion of the Active Directory Integrated App configuration page
	// on the Azure management Portal. If you make any changes to the above SAML configs,
	// you will need to upload this file again to your server.
	saml.identity(function(err, data) {
		var path = PATH.join(__dirname, 'federationmetadata.xml');
		fs.writeFileSync(path,data);
	});

	passport.use(saml);


	var users = [];

	function findByEmail(email, fn) {
	for (var i = 0, len = users.length; i < len; i++) {
    	var user = users[i];
    	if (user.email === email) {
      		return fn(null, user);
    	}
    	}
    	return fn(null, null);
    	}

#### SIDEBAR: Understanding the code

This code is called as soon as a request to authenticate the user occurs. We call the findByEmail() method to iterate over the user variable to determine if the email address has previously been loaded. If it has not, we load it. We use this users variable for two purposes. First, to push the token data in to a profile variable which we will display to the user after authentication. Second, it serves as a record of users who have logged in to the application so that we can logout the right user. This is referenced in the `deserializeUser` method you copied above in **Step 5**.

You now have what is required in app.js to run the application with WebSSO

#### At this point, your app.js should look like this:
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
		, SamlStrategy = require('passport-azure-ad').SamlStrategy // This gives you WebSSO capability for Azure AD
		, engine = require('ejs-locals'); 

	var app = express();

	var config = {
		// required options
		identityMetadata: 'https://login.windows.net/GraphDir1.OnMicrosoft.com/federationmetadata/2007-06/federationmetadata.xml',
		loginCallback: 'http://localhost:3000/login/callback/',
		issuer: 'http://localhost:3000',  // this is the URI you entered for APP ID URI when configuring SSO for you app on Azure AAD

		// optional, but required to support SAML logout
		appUrl: 'http://localhost:3000',
		logoutCallback: 'http://localhost:3000/logout/callback/',
		privateCert: fs.readFileSync('./private.pem', 'utf-8'),
		publicCert: fs.readFileSync('./public.pem', 'utf-8'),

	};

	app.configure(function(){
		app.set('port', process.env.PORT || 3000);
		app.set('views', __dirname + '/views');
		app.set('view engine', 'ejs');
		app.use(express.favicon());
		app.use(express.logger('dev'));
		app.use(express.bodyParser());
		app.use(express.methodOverride());
		app.engine('ejs', engine);
		app.use(express.cookieParser('your secret here'));
		app.use(express.session({ secret: 'keyboard cat' }));
		app.use(passport.initialize());
		app.use(passport.session());
		app.use(app.router);
		app.use(express.static(path.join(__dirname, 'public')));
	});

	app.configure('development', function(){
	app.use(express.errorHandler());
	});

	app.get('/', function(req, res){
    	res.render('index', { user: req.user });
    });


	app.get('/login',
	passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
	function(req, res) {
    	res.redirect('/');
	});

	app.post('/login/callback',
	passport.authenticate('saml', { failureRedirect: '/', failureFlash: true }),
	function(req, res) {
    	res.redirect('/');
	});

	app.get('/logout/callback', function(req, res){
		console.log("logout get")
	});

	app.post('/logout/callback', function(req, res){
		console.log("logout post")
	});

	app.get('/logout', function(req, res){
	// We need to redirect the user to the SAML logout endpoint
	// use the saml Strategy to setup the parameters for the logout url
	saml.logout(req, function(err, url) {
    // clear the session cookies
    if(err) {
      res.redirect('/');
    } else {
      // TODO: There is currently a bug with the AAD SAML endpoint that will not redirect to our app. So it is disabled for now
      //res.redirect(url);
      res.redirect('/');
    }
	});
	req.logout();
	});

	app.get('/identity', function(req, res){
	// We need to redirect the user to the SAML logout endpoint
	// use the saml Strategy to setup the parameters for the logout url
	saml.identity(function(err, data) {
    // clear the session cookies
    if(err) {
      res.statusCode = 404;
      res.setHeader("Content-Type", "text/html");
      res.end(err.message);
    } else {
        res.writeHead(200, {'Content-Type': 'application/xml'});
        res.end(data);
    }
		});
	});

	app.get('/account', ensureAuthenticated, function(req, res){
	res.render('account', { user:req.user });
	});



	// Simple route middleware to ensure user is authenticated.
	//   Use this route middleware on any resource that needs to be protected.  If
	//   the request is authenticated (typically via a persistent login session),
	//   the request will proceed.  Otherwise, the user will be redirected to the
	//   login page.
  
	function ensureAuthenticated(req, res, next) {
		if (req.isAuthenticated()) { return next(); }
		res.redirect('/login')
		}
  

	// Passport session setup.
	//   To support persistent login sessions, Passport needs to be able to
	//   serialize users into and deserialize users out of the session.  Typically,
	//   this will be as simple as storing the user ID when serializing, and finding
	//   the user by ID when deserializing.
  
	passport.serializeUser(function(user, done) {
	done(null, user.email);
	});
  
	passport.deserializeUser(function(id, done) {
	findByEmail(id, function (err, user) { // we will use FindByEmail later in the code
    done(err, user);
    });
    
    });

	// Keep a reference to the saml Strategy as we will need it in /logout
	var saml = new SamlStrategy(config, function(profile, done) {
    	if (!profile.email) {
      		return done(new Error("No email found"), null);
    	}
    // asynchronous verification, for effect...
    process.nextTick(function () {
      findByEmail(profile.email, function(err, user) {
        if (err) {
          return done(err);
        }
        if (!user) {
          // "Auto-registration"
          users.push(profile);
          return done(null, profile);
        }
        return done(null, user);
      })
    });
	});

	// Save the Service Federation Metadata XML file to the app directory.
	// File is saved as federationmetadata.xml
	//
	// In order to run your app on localhost, you will need to upload this file to
	// a server. You will then have to update the Federation Metadata URL in the SSO
	// settings portion of the Active Directory Integrated App configuration page
	// on the Azure management Portal. If you make any changes to the above SAML configs,
	// you will need to upload this file again to your server.
	saml.identity(function(err, data) {
		var path = PATH.join(__dirname, 'federationmetadata.xml');
		fs.writeFileSync(path,data);
	});

	passport.use(saml);


	var users = [];

	function findByEmail(email, fn) {
	for (var i = 0, len = users.length; i < len; i++) {
    	var user = users[i];
    	if (user.email === email) {
      		return fn(null, user);
    	}
    	}
    	return fn(null, null);
    	}


	http.createServer(app).listen(app.get('port'), function(){
	console.log("Express server listening on port " + app.get('port'));
	});
	```
	
### Step 9: Create an index.ejs file

Express comes with Jade view engine by default, but we will use the ejs template engine instead. 

Change your directory to **azuread/views** and create an `index.ejs` file with the following:

	<% layout('layout') -%>
	<% if (!user) { %>
	<h2>Welcome! Please log in.</h2>
	<% } else { %>
	<h2>Hello, <%= user.givenName %>.</h2>
	<% } %>

### Step 10: Create an account.ejs file to display the graph data

Change your directory to **azuread/views** and create an `account.ejs` file with the following:

	<% layout('layout') -%>
	<p>displayName: <%= user.displayName %></p>
	<p>givenName: <%= user.givenName %></p>
	<p>familyName: <%= user.familyName %></p>
	<p>email: <%= user.email %></p>
	<p>provider: <%= user.provider %></p>
	<p>issuer: <%= user.issuer %></p>
	<p>ID: <%= user.id %></p>
	<p>nameID: <%= user.nameID %></p>

### Step 11: Create a layout.ejs file

While in the **azuread/views** create a `layout.ejs` file with the following information:

	<!DOCTYPE html>
	<html>
	<head>
		<title>Windows Azure Active Directory Identity Example</title>
	</head>
	<body>
		<% if (!user) { %>
			<p>
			<a href="/">Home</a> | 
			<a href="/login">Log In</a>
			</p>
		<% } else { %>
			<p>
			<a href="/">Home</a> | 
			<a href="/account">Account</a> | 
			<a href="/logout">Log Out</a>
			</p>
		<% } %>
		<%- body %>
	</body>
	</html>
	
### Step 12: Run the application locally

To test the application on your local machine, perform the following steps:

From the command-line, change directories to the **azuread** directory.

Use the following command to launch the application locally:

`node app.js`

Open a web browser and navigate to http://127.0.0.1:3000.

**To immediately redirect to login**, use http://127.0.0.1:3000/login

### You're Done

You've just built a very simple Node app that uses the SAML-P protocol and Windows Azure AD authentication.

For information about using Graph API queries in your Node apps, see:  [Windows Azure Active Directory Graph API using OAuth2 with node.js](https://github.com/MSOpenTech/AzureAD-Node-Sample/wiki/Windows-Azure-Active-Directory-Graph-API-Access-Using-OAuth-2.0)
