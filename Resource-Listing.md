<h2> Resources <h2>

<h4> Web resources (webpage) </h4>

* MainPage with username zitongzh: url: localhost:8081/MainPage/zitongzh
* Profile with username zitongzh: url: localhost:8081/Profile/zitongzh 
* Login Page: url: localhost:8081 
* View yfmao's profile with username zitongzh: url: localhost:8081/GuestProfile/zitongzh/yfmao

<h4> Data resources (mySQL database) </h4>

Users: username and password are required for all users, icons are default assigned to every new user. Every time of login the time will be recorded. A status of account is locked or not is also appended in every row to indicate whether the account is locked or not.

Posts: posts contain text and photos of the uploaded content. One unique identifier for all post will also be generated for every post. The post has status of private and public, which controls the visibility of the post to friends and simply follows. 

Comments: comments are related to the post by referencing foreign key constraints. The comments are also assigned with identifier of ids, and privacy controlling variable to restrict non-friend people to access to it. 

Tags in post: We split tagging out of Posts, meaning that now it is more efficient to search out the tags in the post using group function.

Tags in comments: We split tagging out of Comments, meaning that now it is more efficient to search out the tags in the post using group function.

Likes: Likes are post-id and username pairs, meaning that the user with username likes the post with post-id. The likes table is easy to drop the non-existed users and deleted posts because it is bounded by foreign key constraints.

Follows: Follows save the paired username (following person, followed person) in the table, which is convenient to search out the target friends in the name list.