Prototype Testing Instructions:

User to User Relations:
1. Navigate to the project homepage at https://wan-willahelm-webdev.herokuapp.com/project/#!/  (If you decide to run the script on your local computer, you will need to set these following environment variables on your local environment: SESSION_SECRET, GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, and GOOGLE_CALLBACK_URL.

2. Select Register from the menu and create a first user, then create a second user. 

3. Login as the first user, navigate back to home page, and search for a movie title using the search bar. Be sure to trust the script, otherwise search will not work.

4. From the movie results page click on your desired movie title to view the details page.

5. Add a nice comment about the movie and introduce yourself, saying "Hi, my name is "username".  Click submit to submit your comment.

6. Log out and log in as the second user you created.  Repeat sets 4-5, but make sure to search and select the exact same movie that you commented on as the first user.  Notice that the comment is still there.

7. After adding your own comment, click on the user icon to the right of the first users comment to navigate to add the user to your following list.  

8. Click on the user profile button on the bottom right of the page to navigate to your own profile and see the other user listed among those your are following. You should now see on both profiles a list containing the user/s who you have followed. ***** We ran out of time to implement this fully.  It works, but we have duplicates of followed users. *****

Admin to User Relation:

** If you would like to test the admin feature, you will have to create another user and go into the database manually to change the role attribute of user from "USER" to "ADMIN". **

1. Login as admin and navigate to the profile. 

2. Click on the Admin button. 

3. On the Admin page, you can delete other users by clicking the "x" next to the username. 

User to Domain Object Relations:
1. Login as one of the users you have created and navigate to your profile page.  From your profile page, click on the Watchlists button.  From the Watchlists page, click the plus icon and create a watchlist with a title.

2. After you have created a watchlist, navigate to the homepage and search for a movie.  When you have found one you like, click the title to navigate to the details page for that movie.

3. Find the dropdown box labeled "Add to" and click on the name of the watchlist you just created to add the movie to that watchlist.  If you have multiple watchlists you can select the list to which you would like to add the movie.  You will now be able to see any movies you add to any of your watchlists. 