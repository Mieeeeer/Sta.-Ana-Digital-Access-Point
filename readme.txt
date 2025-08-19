Sta. Ana Central Elementary & National High School  Digital Access Point: Website, LMS, and Student Portal

Members:
	Boquel, Herrick Van Elmer
	Gelvero, Fritch Angelo
	Gumata, Andrey Lexter
	Icban, Meill Froy
	Tulbanos, Charles Marky





//Necessary Folders and Files
The sta-ana-final folder contains all the necessary codes for the Sta. Ana Central Elementary and Sta. Ana National High School Website as well as the Content Management System (CMS) of the website

The sta.anaLMS folder contains all the necessary codes for the Sta. Ana School Portal

The school_portal.sql holds all the data needed for the school portal including the login credentials of the students. It also holds the login credentials of the admin for the CMS. To make it work, you must import the school_portal.sql to phpMyAdmin

The MongoDB folder holds all the data needed in the School Website. For it to work you must create a new database named "Sta_Ana" and create new collections with the same name as the JSON files (remove the Sta-Ana.) in the MongoDb Compass. The MongoDB.png would serve as a basis on what it should look like. 




//Website links and login credentials
To access the website you can use http://localhost/sta-ana-final/home.php and it will redirect you to the home page


Only admins can login to the CMS and the link is http://localhost/sta-ana-final/login.php
You can use this login credential for the admin:
	username: ADM0001
	password: Ambot12


In the school portal as of now students can only view their grades and change profile picture. 
You can use the link http://localhost/sta.anaLMS/login.php
You can use the following login credentials of the students:
	LRN: 129557100365
	password: c00lmeill

	LRN: 1234567890
	password: maria123

	LRN: 2345678901
	password: juan456

	LRN: 3456789012
	password: ana789

	LRN: 4567890123
	password: pedro321

	LRN: 5678901234
	password: carla654