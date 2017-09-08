# Quickstart 

By default, sprout-spring-boot-starter maps the root ["/"] url to the SPA controller. This starter can be added to an existing spring-boot app, but keep this in mind when configuring your MVC routing.  

We will start with a new Spring Boot app created with the initializr - [https://start.spring.io/](https://start.spring.io/)

I've added 3 dependencies - Web, Thymeleaf, and Security -   

![Initializr](https://github.com/savantly-net/sprout-spring-boot-starter/blob/master/src/test/resources/images/initializr.png?raw=true)


Download the spring-boot project and open it in your preferred editor -  
![Demo Project](https://github.com/savantly-net/sprout-spring-boot-starter/blob/master/src/test/resources/images/demo-structure.png?raw=true)  

Add the *sprout-spring-boot-starter* dependency to the pom.xml  
Be sure to use the latest version - This wiki page may not be up to date.  

    <dependency>
        <groupId>net.savantly.sprout</groupId>
        <artifactId>sprout-spring-boot-starter</artifactId>
        <version>0.0.1-RELEASE</version>
    </dependency>


Run your spring-boot app, and access the site in the browser - http://localhost:8080/   

`mvn spring-boot:run`



You may be prompted for a username and password. The username is "user" and the password is available in the console output.  
![console output](https://github.com/savantly-net/sprout-spring-boot-starter/blob/master/src/test/resources/images/default-password.png?raw=true) 

Your Sprout/Spring SPA framework is ready to start customizing!  



# Adding client modules

So you have a blank home page, with a navigation bar and footer. We'll add a custom "home" module to change up the landing page.  
This is the typical structure for client side modules -  
![Typical Structure](https://github.com/savantly-net/sprout-spring-boot-starter/blob/master/src/test/resources/images/client-module-structure.png?raw=true)  

The server side components will scan your 'static/modules' folder and register the js and css files automatically for you in the browser.  
For this example, we will not use all the options.  
In your project, create the path "src/main/resources/static/modules/home" to house our new "home" module.  

In your "home module" folder, create a file "home.module.js" with the following content -  
`ApplicationConfiguration.registerModule('home');`  

This will register a new module with the client side framework [Angular JS].  

Create a new folder "src/main/resources/static/modules/home/config"  

In the new "config" folder, create a file "home.config.js" with the following content -  
`angular.module('home').run([function(){}]);`  

This is where you can customize the initialization of your module. For example, adding menu items to interact with it.  


In the new "config" folder, create another file "home.routes.js" with the following content -
```
angular.module('home').config(['$stateProvider', '$urlRouterProvider',
	function($stateProvider, $urlRouterProvider) {
		// Redirect to home view when route not found
		$urlRouterProvider.otherwise('/');

		// Home state routing
		$stateProvider.
		state('home', {
			url: '/',
			templateUrl: 'modules/home/views/home.view.html'
		});
	}
]);
```
We're using the angular router to setup MVC on the client side.  

Let's finally add the folder and file "src/main/resources/static/modules/home/views/home.view.html" with the following content -  
`<h1>It Worked!!</h1>`  


Refresh your browser, and you should now see your new module being rendered as the default view!  
![Success](https://github.com/savantly-net/sprout-spring-boot-starter/blob/master/src/test/resources/images/example.png?raw=true)  


# Adding Menu Items  
Sprout Core JS provides a 'Menus' service to add/remove menu items.  
Modify the "src/main/resources/static/modules/home/config/home.config.js" file like the following, to see how easy it is to add custom menus from your modules -  

```
angular.module('home').run(['Menus', function(Menus){
	
	// Adding items to the main menu 
	Menus.addMenuItem({
		menuItemId: 'mainMenuItem',
		title: 'Main Menu Item', 
		location: '/'
	});
	Menus.addMenuItem({
		menuItemId: 'LogMenuItem',
		title: 'Log event', 
		menuItemType: 'callback',
		callback: function($event){
			console.log($event);
		}
	});
	
	
	// Adding items to a new Menu
	Menus.addMenu({menuId: 'anotherMenu', title: 'Another Menu', roles: ['ADMIN']});
	
	Menus.addMenuItem({
		menuId: 'anotherMenu',
		 menuItemId: 'exportFileMenuItem',
		 title: 'Export',
		 menuItemType: 'callback', 
		 callback: function($event){console.log($event);}, 
		 isPublic: false, 
		 roles: ['user'], 
		 position: 1
	});
	
	Menus.addMenuItem({
		menuId: 'anotherMenu',
		menuItemId: 'ExampleMenu',
		title: 'Example Menu', 
		menuItemType: 'dropdown',
		roles: ['ADMIN']
	});
	Menus.addMenuItem({
		menuId: 'anotherMenu',
		menuItemId: 'ExampleMenuItem',
		title: 'Example Item', 
		location: '/', 
	});
}]);
``` 