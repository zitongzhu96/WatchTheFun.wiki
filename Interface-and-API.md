<h2> 1. Interface </h2>

<b>Table of all main function interface:</b>

| Function, parameters, and responds | Description   |
| --------------------------------- | ------------- |
| verifyLogin(user, password): status | Input username and password and return the autherization result |
| newUser(user, password, usericon):status | Input username and password and insert into database and return the status |
| setPrivate(privacy):set-private | Input privacy status and reset the private |
| addPost(user):icon | Input username and return the user's icon | 
| injectMain(username,pic, txt,date,post_id,tag,privacy):status | Input all post information and get a status of inject |
| addIcon(user): icon | Input username and return his icon |
| changeIcon(img, username): icon | Input username and image and return to update |
| InjectAll(username,pic, txt,date,post_id,tag,privacy):sortedContent | Input all post information and get a status of inject |
| suggestFriend(username): [username, icon] | Input username and random return 5 username and icon that not your friend |
| getFollowing(username): [username, icon] | Input username and return all followings' username and icon |
| getFollower(username): [username, icon] | Input username and return all followers' username and icon |
| goProfile(username):status |Input username and check if the user is exist then go to the user's url |
| followUser(followHost, followGuest):status | Input followHost and followGuest to insert the follow relationship in database and return insert status |
| searchUser(searchname): status | Input searchname and go to his url and return the response if the user exist or not. |
| addLike(username, post_id, likestatus): status | Input username, post_id and likestatus and return a new status to change the button or catch error. |
| addContent(post_id, username, text, cmt_id, tagging):status | Input username, post_id, and return a new status to change the button or catch error. |
| deletePost(post_id,username): status | Input username, post_id and return delet status to refresh the page or catch error. |
|deleteComment(comment_id, username): status | Input username, post_id and return delet status to refresh the page or catch error. |

<h2>API</h2>
<b>A table listing your endpoints (URI), HTTP method, request body, HTTP responses, </b>
<table border="1">
<thead>
  <th>URI</th>
  <th>HTTP Method</th>
  <th>Request with the parameters </th>
  <th>Response as a JSON Object</th>
</thead>
<tbody>
<tr><td>/login</td><td>POST</td><td>{username,password}</td>
<td>if verified: res.json({name: username,status: 'success'}); otherwise: res.json({status: 'fail'});</td></tr>
<tr><td>/register</td><td>POST</td><td>data: {'username': $scope.username,'password': $scope.password}</td>
<td>if verified: res.json({name: username,status: 'success'}); otherwise: res.json({status: <TYPE of mistake>});</td></tr>
<tr><td>/newpost</td><td>POST</td><td>data: {'username': href_list[href_list.length-1],'picture': document.getElementById("preview-image").src,'text': $scope.outtxt,'time': dt,'post_id': dt + " by " + href_list[href_list.length-1]}</td>
<td>res.json({status: 'success'});</td></tr>
<tr><td>/addIcon</td><td>POST</td><td>data: {'username': href_list[href_list.length-1]}</td>
<td>res.json({status: 'success',result: JSON.stringify(result)});</td></tr>
<tr><td>/changeIcon</td><td>POST</td><td>data: {'user': href_list[href_list.length-1],'img':img}</td>
<td>res.json({status: 'success',result: JSON.stringify(result)});</td></tr>
</tbody>
<tr><td>/injectMain</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({status,result,like,count,comment,tag});</td></tr>
<tr><td>/injectAll</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/following</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({[users});</td></tr>
<tr><td>/follower</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({[users]});</td></tr>
<tr><td>/searchUser</td><td>GET</td><td>params: {'username': href_list[href_list.length-1],searchname}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/follow</td><td>POST</td><td>data: {'username': href_list[href_list.length-1],follow_guest}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/addLike</td><td>POST</td><td>data: {'username': href_list[href_list.length-1],posterId}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/cancelLike</td><td>POST</td><td>data: {'username': href_list[href_list.length-1],posterId}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/addComment</td><td>POST</td><td>data: {post_id, username, text, cmt_id,tagged;}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/goFollowing/:followGuest</td><td>GET</td><td>params: {host, guest}</td>
<td>res.json({status,info});</td></tr>
<tr><td>/countFollowing</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({countFollowing});</td></tr>
<tr><td>/countFollower</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({countFollower});</td></tr>
<tr><td>/countPost</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({countPost});</td></tr>
<tr><td>/followStatus</td><td>GET</td><td>params: {'username': href_list[href_list.length-1],follow_guest}</td>
<td>res.json({status});</td></tr>
<tr><td>/followSuggest</td><td>GET</td><td>params: {host,guest,followstatus}</td>
<td>res.json({status});</td></tr>
<tr><td>/suggestFriend</td><td>GET</td><td>params: {'username': href_list[href_list.length-1]}</td>
<td>res.json({[username]});</td></tr>
<tr><td>/deletePost</td><td>POST</td><td>params: {post_id}</td>
<td>res.json({status});</td></tr>
<tr><td>/deleteComment</td><td>POST</td><td>params: {cmt_id}</td>
<td>res.json({status});</td></tr>

</table>