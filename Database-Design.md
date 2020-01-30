<h1> 1.Model your entire app (all levels) database using Entity-relationship model </h1>
<h3>1.1 Entity and relationship design</h3>

The components contained in the database are posts, user information, followings records, comments, tags and likes. 

If we include everything in one table, then there will be enormous redundancy in the table. The redundancy comes from rewriting the post and username repeatedly for recording likes and comments, which contains little new information but taking lots of memory. Therefore, we decide to split out the relationships from users and posts.

Our design satisfies 3-NF format, which means the main key decides everything in each table, and there is no implicit relationship in the non-key columns. This guarantees the clarity of relationships among tables.

Also, the reason we didn't choose MongoDB is the cost of maintenance is much higher than MySQL. The 3-NF format makes sure of the independence of relationships and entities, which means the change in relationship won't change the content of entities mistakenly. However, NoSQL combines everything together into one collection, if something is wrong in one piece, then the whole collection goes wrong, which will cause much larger negative effect to the system.


<h3>1.2 Entities and their Attributes</h3>

<h5>1.2.1</h5> We have two entities: user_info for user information, and post_content for recording content in the posts. 

<h6>1.2.1.1</h6>  user_info has attribute of username, password and icon, where username is unique to every user. Therefore, the main key of this table will be username. 

<h6>1.2.1.2</h6>   post_content has attribute of post_id for post uniquely identification, username for recording the person who posts this content, picture for the image URL in the post, text for the character contents in the post and time for the datetime of the creation of this post. The post_id will be the main key for this table, and the foreign key constraint will contain username referring to the username in the user_info table.

<h5>1.2.2</h5>  We have four relationships: follow for maintaining the relationships among users, like for saving the preference of posts from all users, tag for recording the interaction from posts to users, and comment for text interactions under the posts.

<h6>1.2.2.1  follow </h6>
follow has two attributes, follow_host and follow_guest. Both two attributes are having foreign key referring to username in table user_info. This means the follow relationship is limited in the scope of existed users. This relationship is many to many relationship, since one follow host can follow zero to many people, and one follow guest can also be followed by zero to many people. 

<h6>1.2.2.2 like </h6>
like has two attributes, username and post_id. username is defined to have the foreign key of username in user_info table, while the post_id has the foreign key of post_id in table post_content. The foreign key reference defines the limit of like relationship in existed users and existed posts. This relationship is many to many relationship, because one person can like many posts, and one post may have accumulated many likes from many people.

<h6>1.2.2.3 tag</h6>
tag has two attributes, tagged_user and post_id. post_id refers to post_id in table post_content. tagged_user lists one of the users tagged in the post and has the foreign key username in table user_info. The relationship is many to many relationship, because one person can be tagged in multiple posts, and one post can also tag many people.  

<h6>1.2.2.4 comment</h6>
comment has four attributes, cmt_id for unique identifier, cmt_content for recording the text of one comment under certain post_id by specific username. The two foreign key constraints are username referring to username in table user_info, and post_id in table post_comment. The application of foreign keys will restrict the scope of comments into existed users and posts. The relationship is many to many, since many people may have their comments under the same post, while one person can make comments under many posts.

<h3>1.3 ER Diagram</h3>

![The diagram of the database](https://github.com/cis557/cis557project-19fa-m1-2-1team/blob/master/ER%20diagram.png)

<h1>2. Translate your Entity-relationship model into a relational schema </h1>
<h3>Schema of entities and relationships:</h3>

* user_info(<U>username</U>:varchar(12), password:varchar(15), icon:LONGTEXT)

* post_content(<U>post_id</U>:varchar(100), username:varchar(12), picture:LONGTEXT, text:MEDIUMTEXT, time:MEDIUMTEXT);

* follow(<U>follow_host</U>:varchar(12), <U>follow_guest</U>:varchar(12))

    -follow_host REFERENCE user_info(username)

    -follow_guest REFERENCE user_info(username)
* like(<U>username</U>:varchar(12),<U>post_id</U>:varchar(100))

    -username REFERENCE user_info(username)

    -post_id REFERENCE post_content(post_id)
* comment(<U>cmt_id</U>:varchar(120), post_id:varchar(100), cmt_content:varchar(200), username:varchar(12))

    -post_id REFERENCE post_content(post_id)

    -username REFERENCE user_info(username)
* tag(<U>tagged_user</U>:varchar(12), <U>post_id</U>:varchar(100))

    -tagged_user REFERENCE user_info(username)

    -post_id REFERENCE post_content(post_id)

<h1>3.Provide a NoSQL (MongoDB) version of your Entity-relationship model: </h1>

In the NoSQL version, we didn't put the keys of relations between user_info and post_content into separate tables(collections) because NoSQL can store all the information into an array of json so it is not necessary to store each follow/like/comment/tag to post_id/username one-by-one. In addition, NoSQL does not has a 'Join' function so it is not convenient to make them independent. The new collections are modeled below:

* Collection user_info:
    -<B>_id</B> holds an <B>ObjectId</B>

    -<B>username</B> holds a <B>string</B>

    -<B>icon</B> holds a <B>string</B>

    -<B>password</B> holds a <B>string</B>

    -<B>follow</B> holds an embedded document that contains the fields <B>following</B> and <B>follower</B>

* Collection post_content:
    -<B>_id</B> holds an <B>ObjectId</B>

    -<B>post_id</B> holds a <B>string</B>

    -<B>time</B> holds a value of the <B>Date type</B>

    -<B>picture</B> holds a <B>string</B>

    -<B>text</B> holds a <B>string</B>

    -<B>liked</B> holds an embedded document that contains the field <B>likedby</B>

    -<B>commented</B> holds an embedded document that contains the field <B>cmt_id</B>, <B>cmt_content</B>, and <B>username</B>

    -<B>tagged</B> holds an embedded document that contains the field <B>tagged_user</B>

<h1>4. Create a SQL script file that will contain SQL queries to create and populate your database. </h1>

* See the file named MySQLdump.sql in the code area.

<h1>5. the Roles Each Member Played</h1>

* Design database for the project in all levels: Zitong Zhu, Yifeng Mao
* Describe entities relationship and draw ER diagram: Yifeng Mao
* Write schema for MySQL and NoSQL: Zitong Zhu
* Create a SQL script file that will contain SQL queries to create and populate your database: Zitong Zhu
* Work on Wiki Document: Zitong Zhu, Yifeng Mao
