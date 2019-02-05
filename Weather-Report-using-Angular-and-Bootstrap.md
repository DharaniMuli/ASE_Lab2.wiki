# Introduction:
	We developed an application which gives weather report, containing current and hourly forecast of US states and Cities.
### Features:
1.	Search by State and City
2.	View Details like temperature, weather condition, wind speed, pressure, humidity and hourly forecast.
3.	By default, it gives us Kansas City weather report.
4.	Display error message when user enter wrong data.

# Objectives
Our objective is to build a weather report using Angular, Bootstrap, WebStorm (IDE)
### Prerequisites to build our project:
1.	 Any IDE: We are using WebStorm which assists us to use most popular frameworks.
2.	 Node.js: Should be included into development environment. Required versions: 8x or 10x
3.	 npm: It’s a registry used to manage dependencies for node.js
4.	 Weather forecast APIs in order to fetch service and display weather data
5.	Installed Angular CLI globally using npm commands.
6.	Installed Bootstrap.
7.	Install angular chartjs to the project 

# Implementation: 
1.	Create an angular project using following command in angularcli / webstorm terminal.
       _ng new projectname_
 * Once we create a project, by default component called “App” will be created.
This component acts as a main component of the project
2.	Next, create few other components for the project using following command ng generate component componentname. The “app.module.ts” has reference for these components.
* Home Component main work
 i. A form that takes two inputs State and City
 ii.Displays Hourly Report 
* Temperature Component: 
 i. Displays Weather Report and Forecasts Report
![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/1.png)

3.	After providing state and city, we have to fetch data from services, to achieve that, 2-way data binding needs to be done. 
a.)The two data binding in the angular is achieved through [(ngModel)] 
b.)Make sure “FormModule” is imported and declared in the “app.module.ts”

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/8.png)
![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/4.png)

c.)As I said before, an angular service is required to fetch the data from service. So, for that we need to create a service and that can be created using following command i.e ng g s “service name”. 
We have created a method here to receive weather services using weather apis

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/2.png)

d.)In order to access this service method in any other components, import the service in the component and create an instance for the service in the constructor. 

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/3.png)

e.)Also import the “DataService” into app.Module.ts  and add the service to providers array.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/4.png)

f.)Moreover as we are getting service through http we should also import “HttpClient” package into “data.service.ts” and “HttpClientModule” under app.Module.ts  and include HttpClientModule  in the imports.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/5.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/6.png)

g.)Once we hit “Get Report” button, we fire a request to “forecastWeather()” method which inturn calls “getDataFromService” method to get data from Data Service.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/7.png)

h.)As I said before we have 2 components , now in order to passed data from one component (Home Component) to other component (Temperature Component) we should do Components interaction. 
i.)For that first we need to do property binding to the child component selector, in this way we are sending data from parent component to child component.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/13.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/9.png)

4.	Now we should allow child component to receive data from parent component, that can be achieved by declaring properties using input decorator and importing “Input” from angular/core in child “.ts” file.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/10.png)

5.	Moreover, As you can see we have also implemented chart to display hourly data ..for this we included angular 

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/12.png)

Later, the necessary business logics are implemented into each component to make sure the project satisfies all the requirements.

# Design:
By default we are displaying Kansas City report.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/15.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab2/master/Project_Screenshots/16.png)

# Issues / Limitations:
Chart represented in the UI has the problem of loading previous data and current data which was fixed by nullifying the hourly report array.
# Team Members:
1. Chakra Pavan Kumar Kota  (16283878), ckdcb@mail.umkc.edu
2. Dharani Muli (16286308), dm6f9@mail.umkc.edu
# Conclusion:
This lab Assignment motivated us to kick start working on technologies like Angular, Bootstrap, WebStorm, npm, typescript and Github and now we understood that it is our responsibility to start going deep and learn more about this technologies and we are on the way 😊 .
