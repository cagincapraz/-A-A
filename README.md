Geo-Gallery: Spatial Memory & Photo Sharing Map
GMT 458 – Web GIS Final Project

👤 Student Information
Name & Surname: Çağın Çapraz

Project Theme: A NoSQL-based, location-aware photo sharing gallery with a robust authentication system.

🚀 Project Overview
This project is a Web GIS application designed as a "Travel Gallery" where users can pin their memories to specific locations on a map. Users can click anywhere on the map to add a photo URL and a description, creating a persistent spatial record stored in a cloud database.

🎯 Implemented Requirements
The project fulfills all criteria specified in the final assignment:

NoSQL Database: Data is persistently stored on MongoDB Atlas.

Authentication: A secure login system is integrated to manage user access.

User Roles: Three distinct permission levels are defined: Admin, Editor, and Viewer.

CRUD Operations: Full "Create" (adding points) and "Read" (visualizing points) functionalities are active.

API Development: Built using a RESTful API architecture with Express.js.

🛠️ Technical Stack
The application is built using modern web technologies and GIS libraries:

Frontend: Leaflet.js (for map visualization and spatial interaction)

Backend: Node.js & Express.js (for server logic and API management)

Database: MongoDB Atlas (for NoSQL spatial data storage)

ODM: Mongoose (for database modeling and schema management)

🔑 User Roles & Permissions
To ensure data integrity and security, the following roles are implemented:

Admin: Full access; can add data and manage the system.

Editor: Authorized to add new memory points and photos to the map.

Viewer: Can browse existing points on the map but cannot perform data entry.

💻 Installation & Usage
To run this project locally, follow these steps:

Clone the Repository:

Bash

git clone https://github.com/cagincapraz/Web-GIS-Final-Assignment.git
Install Dependencies:

Bash

npm install
Start the Server:

Bash

node server.js
Access: Open index.html in your browser to start using the map.

📂 Data Structure (NoSQL Schema)
Each photo point stored in the database follows this schema:

username: The name of the user who added the entry.

imageUrl: The web link to the photo.

description: A short description of the memory.

location: Coordinates in GeoJSON format [Longitude, Latitude].

📝 Developer Notes
The application is connected to a live cloud database on MongoDB Atlas.

For testing purposes, database IP access is set to 0.0.0.0/0 (Allow access from anywhere).

The project focuses on low-cost spatial data management and real-time visualization.
