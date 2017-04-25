# Technology

## Local Setup
In building the application, I decided to use the Ionic framework for development.  
[Ionic](https://ionicframework.com/) is an open source, HTML 5 development kit for mobile development that is built on top of [Angular](https://angular.io/) and [Cordova](https://cordova.apache.org/). It supports development for Android, iOS and Windows 10 Mobile and is designed to run natively on these platforms.  
I chose Ionic for a number of reasons, notably because I was already familiar with  the framework from previous college projects, it's completely open source and runs on smart phones with ease.

## Server Setup
For the server side of the application, I created a database using [MySQL](https://www.mysql.com/). In order for Ionic to connect to the database, however, it must be stored on a remote server. To achieve this, I created an account for [Microsoft Azure](https://azure.microsoft.com/en-gb/), which is a cloud computing platform used to build and manage web based applications. With Azure I was able to create a Windows Server virtual machine with it's public IP to be used as the URL for HTTP requests. Using the provided RDP file, I could connect to and manage the virtual machine, and install [WampServer](http://www.wampserver.com/en/).  
WAMP is made up of four components;  **W**indows, the operating system it runs on, **A**pache, the web server, **M**ySQL, which manages the database, and **P**HP, the scripting language used to handle requests. With WAMP installed on the remote server I was able to create my database and required tables using MySQL.

### `user_table`
![user_table](http://i.imgur.com/sVrPyS3.png)  
In the `user_table`, each user is given an `id`, which is a primary key that's auto incremented for each user created. `username` is a unique field, used to get user-specific data with `password` as authentication. `name` is a secondary identifier, for the user's profile.

### `med_table`
![med_table](http://i.imgur.com/C4E8R1V.png)  
In the `med_table`, each medication has an `id`, `med` acts as the name of the medication, `dose` corresponds to the amount the user is taking and `frq` is how often. `user_id` is a foreign key that references the `id` field in the user table. This is used to specify which user the new prescription is created for.

## Client/Server Communication
In order for the application to function, I needed the application to communicate with the database on the remote server. To facilitate this, I decided to create PHP scripts and store them on the remote server which interact with the MySQL database. However, as my prior experience with PHP was limited, I was able to find a [tutorial](http://masteringionic2.com/blog/2016-12-15-using-php-and-mysql-with-ionic/?s=2016-12-15-using-php-and-mysql-with-ionic-2/) online which allowed me to handle `GET` and `POST` requests.

Initially, to confirm that the HTTP requests would be successful, I created a test database along with a PHP script to retrieve data from the Ionic application. Over in Ionic, I created a method in TypeScript which took data from the page's corresponding HTML form, and posted it to server. The PHP script then retrieved the sent data to perform the necessary SQL queries for adding to the database. Once I confirmed the post was successful, I created the correct table for storing users and altered the PHP file and HTML form for the necessary data.  
I then used a similar process for retrieving data from the server into the application through the use of a `GET` request from Ionic, in which I created a test PHP script with a `SELECT` query to send the data from the table back to the client.

User profiles are maintained through the use of the PHP `$_SESSION` variable, which manages the user data based on the login credentials provided. This is achieved by calling `session_start()` at the top of each PHP file that will be using the session data. The `$_SESSION` variable stores the data it's given until `session_destroy()` is called, thus ending the session. This occurs when the user chooses to logout.