**Problem statement:**
At NeuTube, our mission is to develop a website that will allow users to search a movie and video database to learn more about the content that interests them, while at the same time allowing them to stream and share video content and participate in a dynamic community of users.  Registered users are free to like, comment, and share information about the videos they love or hate, but anyone can visit our site for research purposes or to watch free content.

**Solution:**
We plan to use the The Movie Database API to access data, trailers, etc for movies that users may want to research and the YouTube API to provide streaming video content for users to search and watch.  Our site will allow users to favorite movies and videos by adding them to their favorites and/or watch later lists, as well as comment on videos, movies, and reviews.

**Domain objects:**

Professional Movies

_Relation with other Domain Objects:_ 
1. Movies can be in multiple categories
2. Movies can have many reviews and comments
3. Movies can be in multiple watchlist

User-uploaded videos

_Relation with other Domain Objects:_
1. Videos can be in multiple categories
2. Videos can have multiple reviews, comments, likes
3. Videos can be in one channel
4. Videos can be in multiple watchlist

Comments

_Relation with other Domain Objects:_
1. A comment belongs to a specific movie or video
2. A comment can have multiple reply comments

Categories

_Relation with other Domain Objects:_
1. A category has many movies and video


Channel

_Relation with other Domain Objects:_
1. A channel can have multiple videos

Watchlist

_Relation with other Domain Objects:_
1. A watchlist can have many movies and videos

**Human users:**

Anonymous: Anonymous users can view free content and use the search database, but they cannot save favorites or comment on videos.

_Goals:_
1. Search database of movies and videos
2. View extremely limited movies and videos

_User to User relation:_
None

_User to Domain Object relation:_

1. Anonymous user can search for movies and videos
2. Anonymous user can watch limited movies and videos


Registered Unpaid View-only User (limited movie selection): Registered, unpaid users can view content and search the database.  They can also comment on movies and videos and create a list of favorite videos.

_Goals:_
1. Search database of movies and videos
2. Comment on movies and videos
3. Create their movies/videos watchlist
4. View limited movies and videos
5. Follow content creator

_User to User relation:_
1. User can follow multiple users
2. User can report other users

_User to Domain Object relation:_
1. A user can have many watchlists
2. A user can like/favorite many movies and videos
3. A user can make many comments and like many comments
4. A user can report a comment or video

Registered Content Creator

_Goals:_
1. Search database of movies and videos
2. Comment on movies and videos
3. Create their movies/videos watchlist
4. View limited movies and videos
5. Upload videos
6. Create channels

_User to User relation:_
1. Creator can follow multiple users
2. Creator can report other users

_User to Domain Object relation:_
1. A creator can have many watchlists
2. A creator can like/favorite many movies and videos
3. A creator can make many comments and like many comments
4. A creator can report a comment or video
5. A creator can create/delete multiple channels
6. A creator can upload/delete multiple videos

Registered Paid View-only User (without ads):

_Goals:_
1. Search database of movies and videos
2. Comment on movies and videos
3. Create their movies/videos watchlist
4. View all movies and videos without ads
5. Follow content creator

_User to User relation:_
1. User can follow multiple users
2. User can report other users

_User to Domain Object relation:_
1. A user can have many watchlists
2. A user can like/favorite many movies and videos
3. A user can make many comments and like many comments
4. A user can report a comment or video

Moderator: The moderator is a low level admin with access limited to removing policy violating videos or written content.

_User to User relation:_
1. Moderator can remove/block users
2. Moderator can watch users

_User to Domain Object relation:_
1. A moderator can remove videos and movies
2. A moderator can delete/flag comments

Admin (cannot create other admins): An admin can remove/ban users and edit some core functionality of the website.  They can assign moderators, they cannot designate/create other admins.

Super Admin (full access): The super admin has full privileges to edit the website in any way they choose.  This is the site owner/operator who can take the site offline, delete it altogether, and create admins and moderators.


**Potential APIs:**

Paypal 
Google Client Authentication API
Facebook Authentication API
OMDb API
The Movie Database (TMDB)
Youtube 

