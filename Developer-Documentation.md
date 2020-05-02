# Table of Contents
1. Releases
2. Overall Description
3. Features
4. External Interface Requirements
5. Other Nonfunctional Requirements


# Releases

The master branch contains the latest release code.
Thus far, there is only one major release. This is the Version 1.0 that was released in May 2020.


# Overall Description

The EZCat Application aims to make a movie catalogue that is easy to use and contains all of the important features users may desire.

Currently, the application has only been developed for a desktop app. This desktop app should be usable on any operating system that can run Java. Important to note is that the backend utilizes a cloud based database to store the movies and user information. This means that a browser or mobile based application is quite feasible.

## Organization of the Code

The code is organized in a simple way. There is a separate class for each view in the GUI; these classes are affixed with the suffix _Controller_. Each one contains methods that initialize the view to display the desired information based on the given. These view classes work together with their respective FXML layouts that describe the layout of the view. 

The views work together with data classes that assist with the management of the movie and user classes as these have lots of attributes to deal with. 

Lastly, the classes interface with the database through the DatabaseConnector Class. This is where the SQL statements that query the database reside. Due to this connection, the SQL queries are abstracted away behind methods. This eases the changing of a query without having to rewrite the method connections in every single class that utilizes it.

Here one can see the Class Diagram that shows the layout of the classes.

![Class Diagram](https://i.imgur.com/ocEBupk.png)

Here one can see the ER Diagram for the database. The database is designed to be normalized, ensuring that data integrity is sustained as the movie database and userbase grows.

![ER Diagram](https://i.imgur.com/nRccXfE.png)


# Processes

In this section, one can see the communication between objects and in between an object. 

![Sequence Diagram](https://i.imgur.com/EgLLxNY.png)

Perhaps the most important state chart is shown below, the process of adding / requesting to add a movie.

![State Chart: Adding a Movie](https://i.imgur.com/UbvoO0n.png)
