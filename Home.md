AngularJS Routing Example
-------------------------------------
````
var angularFormsApp = angular.module('angularFormsApp',[]);
angularFormsApp.config(function ($routeProvider){
	$routeProvider
		.when("/home",{
			templateUrl: "app/Home.html",
			controller: "HomeController"
		})
		.when("/newEmployeeForm",{
			templateUrl: "app/EmployeeForm/efTemplate.html",
			controller: "efController"			
		})
		.otherwise({
			redirectTo: "/home"
		});
});
````
