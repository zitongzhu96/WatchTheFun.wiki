<h1>CIS 557 Final Project: Watch the Fun</h1>
<p>Watch the fun is a photo sharing web app and it allows user to register/login, post photos and contents and follow friends.</p>

<h2>1. User Stories</h2>
<h3>1.1 User Story Table</h3>

|  User Story Name | Score |
| ------------- | ------------- |
| User registration  | 5  |
| Login/Auth  | 5  |
| User profile page  | 5  |
| Create post / Photo upload  | 5  |
| Activity feed  | 4  |
| Photo likes & unliking  | 2  |
| Follow/unfollow users   | 3  |
| Search users  | 1  |
| Comments  | 3  |
| Editing/Deleting Posts (photo) & Comments  | 3  |
| Follower suggestions  | 1  |
| Tagging photos / @mentions in comments  | 3  |
| Interactive API documentation using Swagger  | 3  |
| Privacy / Visibility control on photos  | 4 |

<h3>1.2 A Description of the Score <h3>

<h4>1.2.1 The user story score depends on: </h4>

*  The difficulty to learn how to implement (Based on knowledge background): 
   - 1 Point : Have some experience.
   - 3 Points: Need to know the new library for the same tool/programming language.
   - 5 Points: Totally new for us.
*  The amount of work to do (Corner conditions):
   - 1 Point : Simple function to implement.
   - 3 Points: Need some nested-loops for corner conditions.
   - 5 Points: Implement based on some functions across many files.

<h4>1.2.2 Explain the Score for Each User Story </h4>

*  User registration: 
   - A field in the Login page to let a user register in our web app.
   - Score(5): To implement this we need to build a router/server, create database, and set controller. It is the start of the whole project and a lot of work needs to be done.

*  Login/Auth:
   - A field in the Login page to let users log in to our web app.
   - Score(5): Use queries to do Authentication, including input validation, access control, and locked policy. Many works to do.

*  User Profile Page:
   - Set the user's own profile page including user information and posts for each user. Have different version for owner and guests.
   - Score(4): Need to set up many functions to fetch data from the database.

*  Create Post / Photo Upload：
   - Set up a window to upload posts including photo and content (and emoji!).
   - Score(5): Need to learn how to read files and save data into the database with many image type of data.

*  Activity Feed:
   - A field to show the posts that your following posted.
   - Score(5): Need to learn how to manage dynamic elements.

*  Photo Likes & Unliking:
   - A button to mark posts as 'Like' or 'Unlike'.
   - Score(2): Won't take a long time since already have experience with the activity feed.

*  Follow/Unfollow Users :
   - A button to mark the user as 'Follow' or 'UnFollow' in the Guest profile page. Also, we need a friend list page to store followers and following.
   - Score(3): Won't take a long time since already have experience with the 'Likes' and 'Active feed'.

*  Search user:
   - A field to search for a user.
   - Score(1): Simple query to implement.

*  Comments :
   - A button to let user comment on a post.
   - Score(2): Won't take a long time since already have experience with 'Create Post'.

*  Editing/Deleting Posts (photo) & Comments  :
   - A button to delete comments on a post or delete the post itself.
   - Score(3): Refresh the page automatically needs some new functions.

*  Follower suggestions  :
   - A field to suggest users who you are not followed.
   - Score(1): A query question and it won't take a long time since already have experience in 'Active Feed'.

*  Tagging photos / @mentions in comments:
   - Users can put @ in post content or comment and users can get a notification.
   - Score(3): Need to cross some tables and files.

*  Interactive API documentation using Swagger：
   - Get API by using Swagger.
   - Score(5): Pretty new knowledge.

*  Privacy / Visibility control on photos:
   - An option when posting to set if it is privacy or public. The status can be changed in profile page, too.
   - Score(4): Need to set a radio button to control the status and need change schema in database.
<h2> 2. Database Design</h2>
[[See 'Database Design' |Database Design]]
<h2> 3. Design </h2>
[[See 'Project Design' Wiki Page| Project Design]]
<h2> 4. Resouces </h2>
[[See 'Resource Listing' Wiki Page|Resource Listing]]
<h2> 5. Interface and API</h2>
[[See 'Interface and API' Wiki Page|Interface and API]]
<h2> 6. Security </h2>
[[See 'Security Design' Wiki Page|Security Design]]
