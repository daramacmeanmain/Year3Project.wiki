# Technology

## Local
In building the application, I decided to use the Ionic framework for development.  
[Ionic](https://ionicframework.com/) is an open source, HTML 5 development kit for mobile development that is built on top of [Angular](https://angular.io/) and [Cordova](https://cordova.apache.org/). It supports development for Android, iOS and Windows 10 Mobile and is designed to run natively on these platforms.  
I chose Ionic for a number of reasons, notably because I was already familiar with  the framework from previous college projects, it's completely open source and runs on smart phones with ease.

## Server
For the server side of the application, I created a database using [MySQL](https://www.mysql.com/). In order for Ionic to connect to the database, however, it must be stored on a remote server. To achieve this, I created an account for [Microsoft Azure](https://azure.microsoft.com/en-gb/), which is a cloud computing platform used to build and manage web based applications. With Azure I was able to create a Windows Server virtual machine with it's public IP to be used as the URL for HTTP requests. Using the provided RDP file, I could connect to and manage the virtual machine, and install [WampServer](http://www.wampserver.com/en/).  
WAMP is made up of four components;  **W**indows, the operating system it runs on, **A**pache, the web server, **M**ySQL, which manages the database, and **P**HP, the scripting language used to handle requests. With WAMP installed on the remote server I was able to create my database and required tables using MySQL.

### `user_table`
![user_table](http://i.imgur.com/sVrPyS3.png)  
In the `user_table`, each user is given an `id`, which is a primary key that's auto incremented for each user created. `username` is a unique field, used to get user-specific data with `password` as authentication. `name` is a secondary identifier, for the user's profile.

### `med_table`
![med_table](http://i.imgur.com/C4E8R1V.png)  
In the `med_table`, each medication has an `id`, `med` acts as the name of the medication, `dose` corresponds to the amount the user is taking and `frq` is how often. `user_id` is a foreign key that references the `id` field in the user table. This is used to specify which user the new prescription is created for.

## Client/Server Communication

### Preparation
In order for the application to function, I needed the application to communicate with the database on the remote server. To facilitate this, I decided to create PHP scripts and store them on the remote server which interact with the MySQL database. However, as my prior experience with PHP was limited, I was able to find a [tutorial](http://masteringionic2.com/blog/2016-12-15-using-php-and-mysql-with-ionic/?s=2016-12-15-using-php-and-mysql-with-ionic-2/) online which allowed me to handle `GET` and `POST` requests.

### Testing
Initially, to confirm that the HTTP requests would be successful, I created a test database along with a PHP script to retrieve data from the Ionic application. Over in Ionic, I created a method in TypeScript which took data from the page's corresponding HTML form, and posted it to server. The PHP script then retrieved the sent data to perform the necessary SQL queries for adding to the database. Once I confirmed the post was successful, I created the correct table for storing users and altered the PHP file and HTML form for the necessary data.  
I then used a similar process for retrieving data from the server into the application through the use of a `GET` request from Ionic, in which I created a test PHP script with a `SELECT` query to send the data from the table back to the client.

### Implementation
Once communication was confirmed to be working, I created the necessary tables that make up my database, `user_table` and `med_table`, as outlined above. With the tables created I could set up the necessary PHP files to facilitate the app's queries. The first of which was the query for creating a user profile and inserting the data into the table.

`INSERT INTO user_table(name, username, password) VALUES(:name, :username, :password);`

In the case of the values being represented by parameter identifiers, e.g. `:name`, these are retrieved by the PHP script from the POST data of the profile creation form using the following:

`$name = filter_var($_REQUEST['name'], FILTER_SANITIZE_STRING, FILTER_FLAG_ENCODE_LOW);`

The variable `$name` is then bound to the parameter `:name`,

`$stmt->bindParam(':name', $name, PDO::PARAM_STR);`

The query is then executed.

User profiles are maintained through the use of the PHP `$_SESSION` variable, which manages the user data based on the login credentials provided. This is achieved by calling `session_start()` at the top of each PHP file that will be using the session data.  
For the user to log in, they must fill out the log in form with the required `username` and `password` fields and tap LOG IN. This executes the following query:

`SELECT med_table.med, med_table.dose, round(12/med_table.frq) as frq FROM user_table INNER JOIN med_table on med_table.user_id = user_table.id WHERE user_table.username = '$username' AND user_table.password = '$password'`

`$username` and `$password` are retrieved by the POST data and used for the MySQL query.  
The user is then brought to the profile page which displays the data from this query using a GET request. If the user navigates to "Add Prescription" via the side menu, they can add a new prescription which is, in a similar fashion to profile creation, submitted using the following query.

`INSERT INTO med_table (med, dose, frq, user_id) VALUES(:med, :dose, :frq, :uid);`

For the `user_id` a separate GET request had to be called upon launching the "Add Prescription" page to retrieve the id, which is then used to specify which profile the new prescription is applied to.

`SELECT id FROM user_table WHERE username = '$username' limit 1;`

With an active prescription in the profile page, the user can select edit or delete from the options menu. Both work in a similar fashion in which the user specifies the name of whichever prescription will be modified, then can either edit that prescription by adding in the new properties, or deleting the prescription from the table.

`UPDATE med_table INNER JOIN user_table on med_table.user_id = user_table.id SET med_table.med = :nMed, med_table.dose = :dose, med_table.frq = :frq WHERE (user_table.username = :username or user_table.id = :uid) and med_table.med = :med;`

`DELETE med_table.* from med_table INNER JOIN user_table on med_table.user_id = user_table.id WHERE med_table.med = :med and (user_table.username = :username or user_table.id = :uid)`

The reason for the choice between `user_id` and `username` is that, while the `username` is passed around the profile, the "Add Prescription" page can only pass the `user_id`. Thus both properties can be used for the same task, depending on which parameter was passed.

The `$_SESSION` variable stores the data it's given until `session_destroy()` is called. 
However, in the case of using `ionic serve` to test the app, I encountered an issue in which the session function appeared to be unusable due to the apparent changing of cookie values per HTTP request, in this case the session data in the log in POST being different to the session data in the GET request to retrieve the profile data.  
Testing on an Android device, however, proved much more reliable and the correct data is sent back and forth between the client and server for the duration of the session. When the user then chooses the "Logout" option from the options menu, the session is ended and they are returned to the home screen.