# Technology

## Local Setup
In building the application, I decided to use the Ionic framework for development. I chose Ionic for a number of reasons, notably because I was already familiar with  the framework from previous college projects, it's completely open source and runs on smart phones with ease.

## Server Setup
For the server side of the application, I created a database using MySQL. In order for Ionic to connect to the database, however, it must be stored on a remote server. To achieve this, I created an account for Microsoft's cloud computing platform, Azure. With Azure I was able to set-up a Windows Server virtual machine. I then installed WampServer onto the virtual machine. With WAMP installed I was able to create my database and required tables using MySQL.

### `user_table`
![user_table](http://i.imgur.com/XBZKwEG.png)  
In the `user_table`, each user is given an `id`, which is a primary key that's auto incremented for each user created. `email` is a unique field, used to get user-specific data with `password` as authentication. `name` is a secondary identifier, for the user's profile.

### `med_table`
![med_table](http://i.imgur.com/C4E8R1V.png)  
In the `med_table`, each medication has an `id`, `med` acts as the name of the medication, `dose` corresponds to the amount the user is taking and `frq` is how often. `user_id` is a foreign key that references the `id` field in the user table. This is used to specify which user the new prescription is created for.

## Client/Server Connection
