[](#top)
# [Ionic Architecture](#arch)
# [PHP Scripts](#php)
# [MySQL Database](#database)

## Ionic Architecture<a name = "arch"></a>
An Ionic application is broken down into four pieces.
### 1. Views
Views refer to html templates and are usually stored in the templates folder of your application. The view is where the markup of your page lives.

Here is an example of a template from my application.
```
<ion-header-bar class="bar-dark">
    <h1 class="title" style="text-align: center">Menu</h1> 
</ion-header-bar>

<ion-content>
    <ion-list style="font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;">
    <ion-item menu-close href="#/app/requests">
        <i class="ion-music-note"> Request A Song</i>
    </ion-item>
    <ion-item menu-close href="#/app/shout_outs">
        <i class="ion-paper-airplane"> Send a Shout Out</i>
    </ion-item>
    <ion-item menu-close href="#/app/bookings">
        <i class="ion-compose"> Bookings</i>
    </ion-item>
    </ion-list>
</ion-content>
```

### 2. Controllers
Controllers do all the heavy lifting in your application as they control the flow of logic. Controllers handle the binding of templates to the view.

An example of a controller.
```
.controller('myCtrl', function($scope) {
	$scope.firstName = "Patrick";
	$scope.lastName = "Moran";
})
```

### 3. Services/Factories
Services and factories are the data layer of an Ionic app. The controller can request data from either services or factories.

An example of one one of my factories
```
.factory('load_admin_songRequests', function($http) {    
        return {
            get : function() {
                return $http.get('http://52.25.228.105/load_admin_requests.php');
            }
        }
})
```
This factory is responsible for making an HTTP Get Request to my server and the php script gets executed. The response is then handled in the controller.

### 4. App configuration
App configuration configures the application. It handles the routing, states and connecting controllers to their templates. This is achieved using the $stateProvider. A default route for the application is usually specified. 

An small snippet of my App Configuration file
```
.config(function($stateProvider, $urlRouterProvider) {
  $stateProvider

  .state('app', {
    url: '/app',
    abstract: true,
    templateUrl: 'templates/menu.html',
    controller: 'App_Ctrl',

  })

  .state('app.login', {
    parent: 'app',
    url: '/login',
    views: {
      'appContent': {
        templateUrl: 'templates/login.html',
        controller: 'Login_Ctrl'
      }
    }
  })
```
[Top](#top)  
### PHP Scripts<a name = "php"></a>
PHP is a server side scripting language used to dynamically build web pages. I use php scripts on my server to query the mySQL database. These scripts handle reading, writing and updating the database.

An example of a php script file.
```
<?php
$x = 10;  
$y = 6;

echo $x + $y;
?> 
```
[Top](#top)  
### MySQL Database<a name="database"></a>
I chose to use MySQL for my database in my project. MySQL is a standard language of choice for all modern database systems. I'm currently learning a lot about relational databases in my Database Management Module so it made sense to use it in my project. 
My database is hosted on an AWS(Amazon Web Service) account and I'm using [WAMP](http://www.wampserver.com/en/). This was free to set up and I was also using this service in another third year module, Database Management. 

#### Database Structure
The database is called dj and it has seven tables.

![alt text](http://52.25.228.105/doc-art/showTables.png)

* Users  
This table stores the users personal login information.
  * email varchar[100]
  * username varchar[100]
  * password varchar[200]

* Shout-Outs  
This table stores all the shout outs sent by the user.
  * id int[10] (primary key - auto increment)
  * name varchar[30]
  * message varchar[200]
  * inserted timestamp

* User_Choice  
This table stores the song requests voted by the user
  * id int[10] (primary key - auto increment)
  * artist varchar[50]
  * title varchar[50]
  * genre varchar[20]
  * inserted timestamp

* The other four tables handle the genres of music - _70_80_90, rock, rnb and charts - They all have:
  * id int[10] (primary key - auto increment)
  * artist varchar[50]
  * title varchar[50]
  * genre varchar[20]

[Top](#top)  

### Index
* [Home](https://github.com/moranpatrick/ThirdYearProject/wiki)
* [Introduction](https://github.com/moranpatrick/ThirdYearProject/wiki/Introduction)
* [System Requirements](https://github.com/moranpatrick/ThirdYearProject/wiki/System-Requirements)
* [Features Of The Solution](https://github.com/moranpatrick/ThirdYearProject/wiki/Features-of-The-Application)
* [Technologies Used and Why?](https://github.com/moranpatrick/ThirdYearProject/wiki/Technologies-Used)
* [Design Methodology](https://github.com/moranpatrick/ThirdYearProject/wiki/Design-Methodology)
* [Future Development](https://github.com/moranpatrick/ThirdYearProject/wiki/Future-Development)
* [Known Bugs](https://github.com/moranpatrick/ThirdYearProject/wiki/Known-Bugs)
* [Conclusions](https://github.com/moranpatrick/ThirdYearProject/wiki/Conclusions)
* [References](https://github.com/moranpatrick/ThirdYearProject/wiki/References)
