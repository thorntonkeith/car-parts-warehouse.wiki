

# Car Parts Warehouse
DRQ PROJECT 2022
Keith Thornton | Data Representation & Querying | 04/01/2023

## Overview
This application was built using the the MERN stack (MongoDB, Express, React and Node). AXIOS was used as the HTTP client and Mongoose was used to connect the application to MongoDB.  This CRUD application is based car part stock management system for a car part sales company. The application consists of a frontend and backend which allows the employees to add/edit or delete a car part in the company’s post relational database which is located on MongoDB.


The application consists of an app.js component a backend component called server_a.js along with 6 more components which are as follows:
•	add.js (For adding new car parts to system)
•	browse.js 
•	carPartComp.js (For displaying Bootstrap card with car part data, editing/deleting car part)
•	carParts.js (Using map () function to render JSON data)
•	home.js (Home screen)
•	modify.js (For editing car parts)
The app was styled using the Bootstrap framework.


## User Guide
1.	Clone repository to your editor of choice.
2.	Open command terminal and run the command “**npm install**”.
3.	While in the same directory path run “**npm start**” to start the frontend of the application which will by default run on port 3000 or in sequence if this port is currently being used.
4.	Open a command terminal in the backend section of the application and run the command “**node server_a.js**” This will start the backend server which will run of port 4000 by default.
5.	From the Home screen click on the add link in the top navigation bar to add a car part to the database
6.	Add the Part Name, image link, make and part number and click “add part”. The part has now been added to the company’s database.
7.	To view the current car parts in the company database, navigate to the browse section of the site by clicking the browse link in the top navigation bar.
8.	From here the user has the option to edit or delete any car part the choose by way of clicking the edit or delete button.

## Technology Used
MongoDB (Post relational database)
Express (Framework)
React.js (Framework)
Node.js (For server)
Axios (HTTP client)
Mongoose (connecting node.js to MongoDB)
Bootstrap (styling framework)
Visual Studio Code (Source Code Editor)



