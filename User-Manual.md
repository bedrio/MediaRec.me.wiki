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



## Connecting the DB and Website

## Summary














