# Updated Detailed Application Requirements:
Mediarec is an application designed to recommend any type of media (anime, music,
movies, books, etc) to friends. This recommendation system will be used with a database
where the users will be able to properly maintain a realistic watch list without the fear of
creating an endless void of lists.

The application will have the following functionalities:
### Watchlist Management
* A user will have the ability to create a media list of any media type (anime,
music, movies, books, etc). This watchlist will be split into three categories
via labels of “Currently Watching”, “Watch Next”, and “Watch Later”.
* The “currently watching” category is the media that the user is consuming
currently (the shows they’re watching, the books they’re reading, etc.). The
“Watch Next” category includes the immediate next media that will go to
the doing category when a spot opens. The “Watch Later” category is akin
to a watch list of future media the user would like to do in the future.
* Each category consists of media that the user can interact with. They can
add, delete, move, edit a media, or click on it for more information about it.
* Each category will have a fixed length size to help the user manage their
list. The number of allowed media in each category can be tweaked by the
user and is unique to their list.
### Recommendation System
* The recommendation system relies on the recommendation object and its
actions. A user object can send a recommendation to another user object
if they are both friends. This recommendation object contains information
about the media being recommended such as Title, its Description, its
Ratings, and the genre Tags (such as horror, comedy, action, etc.).
* The user receiving this recommendation object will have the ability to do
actions on it such as “Accept”, “Reject” or leave it in a “Pending” state.
* We plan on getting the Media image and ratings from an external source
such as IMDb.
### Friends Network
* The user will be able to add and remove friends to their network. A friend
is able to view the user’s list and categories unless the list was set to
private.
* Friends will be able to recommend media to the user.
### Authentication / User Management
* The user object can be created using an email and password which they
can change in the future.
* The user will also have other attributes such as a profile picture, name etc.
* As mentioned above, each user will have the ability to manage their
watchlist and friends network. They can also send and receive
recommendations from these friends.

## Updated ER Diagram:

![image-ER2](https://user-images.githubusercontent.com/43308680/144555007-4c918426-cf80-4e61-a3af-9fc85721bf4e.png)

- Added email to recommendation and notification so that we know what user is
being referenced
- Removed watch_list and media type
- Added category (doing, to do, or planning) to recommendation, and added a
notification ID to Notification