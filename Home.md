Welcome to GifART!

Gifs : "Atleast you are cool on the internet!" 
                                             - are a common phenomenon on the internet today.

GifART is a platform dedicated to gifs, where one can browse, search, like, comment and create gifs. To make it an interactive platform, one can see other user's liked gifs, and follow users to see their liked gifs in their newsfeed.

It satisfies all the project requirements as below:
1. Login/Register: 
         login page is - https://wbdv-sp19-gif-art-client.herokuapp.com/login
         register page is - https://wbdv-sp19-gif-art-client.herokuapp.com/register
2. Home Page:
         home page is -https://wbdv-sp19-gif-art-client.herokuapp.com/home 
         This is available to all user roles with different levels of access.
3. Profile Page:
         profile page is https://wbdv-sp19-gif-art-client.herokuapp.com/profile - accessible from the top right dropdown 
         under the logged in user's name on home page.
4. Search/results: 
         Home page has a big search bar. One can search for either gifs or users (selection of the two choices from the 
         right dropdown on the search bar).
         Search Gifs - the result of this search is fetched from the API.
         Search Users - the result of this search is from the database.
         The search results are displayed on - /gif/search/:keyword 
5. Detail Page: 
         From the search results, or the home page, user can click on the individual thumbnail of the gif to navigate to 
         the detail page. The detail page displays the source of the gif and links. User can like, unlike, delete(if 
         created by them),read comments, make comments and delete their comments.

Apart from this we have the below functionalities as well:
1. Follow/Unfollow Users
2. Upload Gifs (feature available only for content creators)
3. Social-login (login using google)
4. Forgot password - request new password by email. 

Roles available:
1. Normal User can see, search, like, unlike gifs, as well as comment, edit comment, delete comment on gifs.
2. Content Creator - Normal User + create/delete gifs(upload gif)
3. Guest User - anonymous user is not logged in and only has read access, i.e - see, search gifs and read comments on them. For other functionalities they need to be registered and logged in.
4. Admin User - admin can perform CRUD on users of the application.

We've added some fun elements as well, hope you enjoy exploring. If it breaks, remember it wasn't meant to. :)

Team Dracarys



