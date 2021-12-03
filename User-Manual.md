# Manual for MediaRec.me
As per instructions a user manual has been created for the instructor and grader's delight.

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#Introduction">Introduction</a>
    </li>
    <li><a href="#Installing-Dependencies">Installing Dependencies</a></li>
    <li><a href="#Website-Setup">Website Setup</a></li>
    <li><a href="#Database-Setup">Database Setup</a></li>
    <li><a href="#Connecting-the-DB-and-Website">Connecting the DB and Website</a></li>
    <li><a href="#Summary">Summary</a></li>
  </ol>
</details>


## Introduction
Mediarec is an application designed to recommend any type of media (anime, music, movies, books, etc) to friends. This recommendation system will be used with a database where the users will be able to properly maintain a realistic watch list without the fear of creating an endless void of lists.

To start sharing your favorite shows sign up with your email or link your google account.
![image-login11](https://user-images.githubusercontent.com/43308680/144557990-4e363cab-c9b4-4043-9687-6ebc5380cdc2.png)

After login, you can choose to add new shows you've seen by clicking "add new media". From which you will be prompted with a screen to fill details out.
![image-media](https://user-images.githubusercontent.com/43308680/144666083-d7b3a8f2-1526-4ca6-9d4b-2b17dfc983b6.png)

It is recommended that you limit the size of your watchlist so that users don't become overwhelmed with a lot of things on their list. TO do so a filter has been provided where you can set the max number of things in the watch list.

![image-limitsize](https://user-images.githubusercontent.com/43308680/144666400-47223ca0-f78e-490c-ba2b-9277de2f92f5.png)

Clicking the add friend tab will allow you to add friend's on the site by typing in their email address(primary key) to identify them if they exist. The feature works more similarly as a follow button, but is specific enough to whether or not you know your friend's email.

![image-addfriend](https://user-images.githubusercontent.com/43308680/144666598-07858a7f-61e0-496e-bd46-d8a8ed55ba5a.png)


## Installing Dependencies
### [Node.js](https://nodejs.org/en/)

Open a new terminal. Type the following and hit enter:

```curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash```

Close your terminal, then open a new one and type this:

```nvm ls```

You will see something like this:

```system
iojs -> N/A (default)
node -> stable (-> N/A) (default)
unstable -> N/A (default)
nvm_list_aliases:36: no matches found: /Users/adeelimran/.nvm/alias/lts/*
```

Next in your terminal type:

```nvm install 12.18.1```

Once it is installed, it is ready to be used. To use this version, just type this in your terminal:

```nvm use 12.18.1```

Now that it is installed let's check it by doing the following:

```node --v```

This will output "v12.18.1" (which is the NodeJS version you just installed)


To uninstall Node use 
>rm -rf $NVM_DIR ~/.npm ~/.bower




##### For MAC OS(requires [homebrew](https://brew.sh/)):
```brew install node```


### [React](https://reactjs.org/) 

React is a JavaScript library for building user interfaces.

##### Installation

```npm install``` to install all the dependencies, React and React Native among others.

```npm run build``` to build the project (at least the first time)

```npm run serve-web``` to preview in the browser at http://localhost:8000

```npm start``` try if serve-web does not work


## Website Setup

Clone the files from the repository like so in the picture. Save it somewhere and then open visual studio code or whatever your preffered terminal is and open run ```npm start```. It will open a local instance on a port that only you can access with the device you opened it on. If you wish to make the site accessible via the web you can host it with github or AWS, thorugh your prefered service.

![image-clone-repo](https://user-images.githubusercontent.com/43308680/144538413-ce44e5a3-8209-4efc-bc9a-4cb0033540e2.png)

## Database Setup
For this user manual we used AWS Lightsail, but it isn't limited soley to this service alone. 

TO start we should make a AWS account and sign into it. From there choose the [lightsail service](https://aws.amazon.com/lightsail/) and click Databases then the create database button to get started. Choose a location for the instance and a plan to get the database running on the Amazon servers.

Database creation takes just a few minutes for the status to turn to Available, and the database is ready to use. After selecting on your dashboard the database you just created you will see the connection details like the pircture below(NOTE: This is an example not our real DB details).


![image](https://user-images.githubusercontent.com/43308680/144542241-928dfae4-29a7-43d9-8a0f-df744300b577.png)

Now that you've done this your ready to SSH into the Lightsail instance. Be sure that you have the mysql package before doing this step. You can do this doing ```sudo yum install mysql```. After installing and entering in your database credentials your good to go! For our group we used both the terminal and [PGAdmin](https://www.pgadmin.org/) to add tables and test SQL queries. To use our database setup simply copy the file contents [here](https://github.com/bedr2341/MediaRec.me/blob/master/Database/Database-Setup.txt).

![image-ssh](https://user-images.githubusercontent.com/43308680/144546743-db089e4a-e3a8-47b2-9566-91acb71af35f.png)

### PGAdmin Setup

#### Step 1: 
Add a Server by right-clicking on any existing PGAdmin Server. If you not used PGAdmin before, on start up for the first time it will prompt you to make a new server connection.

![image-pgadmin-1](https://user-images.githubusercontent.com/43308680/144550775-73a202c7-2a5e-406b-a1b2-919dcb18b803.png)

#### Step 2:
Copy and Paste the endpoint from the Amazon Lightsails database into the host name/address. Pick a port of your choice or leave the default port as selected then enter the username and password of the server found in the same place as the endpoint on the Lightsail's dashboard.

![image-pgadmin-2](https://user-images.githubusercontent.com/43308680/144551579-ccfce94c-643f-442a-bca7-86d30f86559e.png)

#### Step 3:
Open the server once it has been connected and access the table section by opening the dropdown for Schemas->Public->Tables. RIght click on tables and select the query tool to open the editor from where you can create tables using the ones provided [here](https://github.com/bedr2341/MediaRec.me/blob/master/Database/Database-Setup.txt). Click the little play button at the top of the query editor to execute a query.

![image-pgadmin-3](https://user-images.githubusercontent.com/43308680/144552233-df235639-492e-4232-a69d-bf5226c9f90e.png)


## Connecting the DB and Website

To connect both the database and the Website we created an Application Programming Interface(API) that emulated the queries done in the database. The API makes a post request that substitutes in the user data variables to make the specified row updates.

Start the server using ```node index```

![image-example-statements](https://user-images.githubusercontent.com/43308680/144549568-56048bcd-d9c1-4ab1-9dac-d2f6552d4c3c.png)

## Summary

The website is made with the intention of creating a place where users could easily make and share watchlist shows with their friends.












