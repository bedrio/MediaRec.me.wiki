# Detailed Application Requirements:
Mediarec is an application designed to recommend any type of media (anime, music, movies,
books, etc) to friends. This recommendation system will be used with a database where the users will
be able to properly maintain a realistic watch list without the fear of creating an endless void of lists.

The application will have the following functionalities:

### Watchlist Management
* A user will have the ability to create multiple media lists of any media type (anime,
music, movies, books, etc). Each list will be split into three categories: doing, soon,
and planning.
* The doing category is the media that the user is consuming currently (the shows
they’re watching, the books they’re reading, etc.). The soon category includes the
immediate next media that will go to the doing category when a spot opens. The
planning category is akin to a watch list of future media the user would like to do
in the future.
* Each category consists of media that the user can interact with. They can add,
delete, move, edit a media, or click on it for more information about it.
* Each category will have a fixed length size to help the user manage their list. The
number of allowed media in each category can be tweaked by the user and is
unique to each list.
* There will be one master list that displays all the doing and planning categories of
each list in one.
### Recommendation System
* The recommendation system relies on the recommendation object and it’s
actions. A user object can send a recommendation to another user object if they
are both friends. This recommendation object contains information about the
media being recommended such as Title, it’s Description, it’s Ratings, and the
genre Tags (such as horror, comedy, action, etc.).
* The user receiving this recommendation object will have the ability to do actions
on it such as “accept”, “reject” or leave it in a “pending” state.
○ We plan on getting the Media image and ratings from an external source such as
imdb.
### Friends Network
* The user will be able to add and remove friends to their network. A friend is able
to view the user’s lists and categories, unless the list was set to private.
* Friends will be able to recommend media to the user
### Authentication / User Management
* The user object can be created using an email and password which they can
change in the future.
* The user will also have other attributes such as a profile picture, name etc.
* As mentioned above, each user will have the ability to manage their watchlists and
friends network. They can also send and receive recommendations from these
friends.

## ER Diagram:

![image-ER1](https://user-images.githubusercontent.com/43308680/144555443-1b890739-c021-41fc-b55e-70cc5ba32003.png)

## Implementation Plans

We plan to use the ReactJS (along with Bootstrap) framework to create the front-end of our
application. This will be a web application capable of running on any modern web browser and
operating system. We will be using PostgreSQL for our database as per the assignment
requirements. We will then use Node.js and Express frameworks to create the back-end of the
application and connect it to the database. Furthermore, we will be using AWS to deploy our
application and use Git/Github for version control and project management.

## Video Presentation:

[Link for Video](https://youtu.be/_9-dAuh1a-c)