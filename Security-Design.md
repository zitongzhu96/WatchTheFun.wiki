<h2>1.Access Control</h2>
<h4>1.1 The Way to Implement</h4>
<p>In index.js, use the package of express-session in the router to control login and register</p>

It starts with a new session given to the request when user coming to the login page. The login process must be finished in 3 times, or the account will be locked out. Then, the locked time will be written into database in the user_info table, and the account status in the database will be changed into 'inactive'. For locked accounts, these account will automatically unlock after one day of freezing. 


For almost all functions in the index.js, it needs the verification of browser session before updating or posting some new content to the backend. Thus, middleware function verifySession is included in the preprocessing part of router methods before returning results/errors to angular. 

<h4>1.2 The Place to Implement</h4>

*  index.js: middleware function verifySession(), and router of '/login'.

<h2>2.Input validation</h2>
<h4>2.1 The Way to Implement</h4>
<p>In Login Page, the webapp has some requirments of the username and password:</p>

*  Username: length must be 4-12 and only characters and numbers are allowed.
*  Password: Password should be longer than 8 characters and less than 15 characters, including Capital letters, numbers, letters, and symbols. It cannot be empty when login. 
*  Content: photo uploading only accepts files with photo suffix.

If the inputs do not follow the rules, no change and direction would be made but just report the error message. 
<p>Tools to valid input: Regular Expression</p>

*  Regex for username: "^[0-9a-zA-Z]*$"
*  Regex for password: "^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[$@$!%*?&])[A-Za-z\d$@$!%*?&]{8,14}?

<h4>2.2 The Place to Implement </h4>

*  index.js: '/login' and '/register': Set regular expression and valid input
*  LoginController.js : Report the status of the user's input.
*  Post.js and MainPage.html: limit the form of uploaded files.

<h2>3.Account lockout policy</h2>
<h4>3.1 The Way to Implement</h4>

<p>In Database: user_info, we set two columns to record the users login status: status varchar(45), tryDate varchar(100). status is used to record the user's account is locked or not, and it has a default value "active". The tryDate is used to record the last time that the user clicks on the login button.</p>

*  If the status for the user is "active": When the user login with the correct password, the tryDate would be update.
*  If the status for the user is "locked": When clicking on the login button, an error would be reported.
*  If the status for the user is "locked": If the current time minus tryDate is more than one day, the status changes to "active" automatically.
<p>In Session: We use the session to count the number of the user tried incorrect password. If the count is more than 5 in one day, the status in DB would change to "locked"</p>
<h4>3.2 The Place to Implement</h4>

*  index.js: '/login': The place to read the status and determine if the user is locked or not and count for the time to try to log in.
*  LoginController.js: Report the status of the user's account.
*  MySQL: user_info: The place to record user's account locking status and date.

<h2>4.Specific HTTP status code</h2>
<h4>4.1 The Way to Implement</h4>
<p>Follow HTTP STATUS CODE, to set every response in index.js for specific status codes, including:</p>
<table>
<thead>
  <th>Status Code</th>
  <th>Reason</th>
</thead>
<tbody>
<tr><td>  200 </td> <td> Successful get/post/update/delete</td> </tr>
<tr><td>  201 </td> <td> Create new URL </td></tr>
<tr><td>  400 </td> <td> Invalid input </td></tr>
<tr><td>  401 </td> <td> Incorrect input </td></tr>
<tr><td>  403 </td> <td> Locked status </td></tr>
<tr><td>  404 </td> <td> Not found </td></tr>
<tr><td>  500 </td> <td> Database/server error </td></tr>
</table>
<h4>4.2 The Place to Implement</h4>

*  Every function and response in index.js

<h2>5.Exceptions Handling</h2>
<h4>5.1 The Way to Implement</h4>
<p>Since all funtions we use are Promise and it can catch err by "err" and get response by "res". As a result, all Unexpected error can be catched by "err". For example:</p>

* Read query: connection.query(register,[username,pwd,icon,date],function(err,res) {
              if (err)//Catch the unexpected error.
              else //Do with the result of reading query.
* In AngularJS: (Controller): $http({...}).then(res => {<handle result>},err => {<handle errs}

<h4>5.2 The Place to Implement</h4>

*  In Router: Every function in index.js
*  In Controller: All files(controllers) in javascript folder.

<h2>6.Secured random token</h2>
<h4>6.1 The Way to Implement</h4>
<p>In index.js and app.js, apply JSON web token package</p>

Our project actually needs two tokens. The first one is the token of server and user client, which is initialized after successfully login. The second one is the token of web-socket server and web server, which is initialized in start of web server in app.js.


Client-server token is designed with username, password, and estimated ending time of current session (in milliseconds). These three elements are signed with "watch_the_fun" (our project name). This token can uniquely identify every user and its connection to server, and every time verifyToken function is called in the middleware part of the router methods, the token is taken out from the sessionStorage, and decrypt into three part for further verification.


Web socket server-web server token is uniformly designed. Every time of server and web-socket server communication, the token will be verifed
<h4>6.2 The Place to Implement</h4>

*  index.js : After login sucess, the token is stored in sessionStorage, and the token will be deleted if user selects logout in the navigation bar. 
*  app.js : In the start of web server, the token is stored in the header of web socket server. 


<h2>7.Prepared SQL Statements with parameterized queries</h2>
<h4>7.1 The Way to Implement</h4>
<p>Use "?" to replace the parameters in queries, and put all parameters in order to a list:</p>

* For single parameter: Just use ? to replace the parameters in queries. Such as:
connection.query("INSERT INTO follow (follow_host,follow_guest) VALUES (?,?);",[username,username],function(err) {});
* For list of parameters: put the list of input as a ?. Such as (tagged_ids is a list of strings):
connection.query('SELECT * FROM tag WHERE post_id IN (?) ;',[tagged_ids],function(err,tags){});

<h4>7.2 The Place to Implement</h4>

*  Every query in index.js, by using connection.query function.
