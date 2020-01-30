<h2> Design: </h2>
Our project is based on Javascript development and functionality with AngularJS and RESTful components, combined with mySQL database as backend deployment. The details are shown below:

<h3> 1. Architecture</h3>

   - 1) We choose the implementation of frontend by using RESTful component -- AngularJS. Since AngularJS provides developers an options to write client side applications using JavaScript in Model View Controller (MVC), in which the components are independent from each other. Also, applications written in AngularJS could be adaptable to multiple variations of browser, which is friendly to us because we didn't have too much developing experience.

   - 2) We choose mysql as the implementation of the backend database, since mySQL is easier for us to optimize the query sequence. Also, mySQL is more consistent in data storage and data updating due to strong key to key relationship constraint by foreign keys reference. Last, it is more compatible to inject query variables into Express router via mySQL by sending parameters in Request object.

<h3> 2. Framework used </h3>

* Rest: Controller of the application. 
* Express: The way to implement server /router, connecting view with back-end database.
* AngularJS: Frontend view implementation and connector to express and RESTful application. 
* HTML: Build the view in general, accept controlling from the controller
* CSS: Detailed view description.
* MySQL: Store data for user information
* Test: Jest / Jest fetch mock --- Unit-testing
       Selenium / Jest / Jest Selenium --- Functional Testing
