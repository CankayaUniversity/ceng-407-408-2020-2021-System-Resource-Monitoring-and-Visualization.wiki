CANKAYA UNIVERSITY



Software Requirements Specification
Simulacrum: Creating a Website with Bootstrap
   		Füsun Funda AKAY-201511001, İbrahim Arda ACAR-201611003
					     03/12/2020











Table of Contents

** 1 INTRODUCTION **	2


1.1	Purpose	2

1.2	Scope of the Project	2

1.3	Referances	3

# 2	OVERALL DESCRIPTION	3

2.1	Product Perspective	3

2.2	Assumptions and Dependencies	3

3	REQUIREMENTS SPECIFICATION	3

3.1	External Interface Requirements	3

3.2	Functional Requirements	3

3.2.1	Login Function	3

3.2.2	Register Function	4

3.2.3	Forgot Password	4

3.2.4	Reset Password	4

4	Software System Attributes	4

4.1	Portability	4

4.2	Usability	4

4.3	Adaptability	4

4.4	Scalability	4


# 1	INTRODUCTION

# 1.1	Purpose

The purpose of this document is to describe a simulation called Simulacrum: Building a Website with Bootstrap. This website will be Admin panel simulation. The manager will be able to view the data in visual design.

# 1.2	Scope of the Project

Dealing with data is normally difficult. You get a headache when you work hard with numbers. This website will be an Admin panel simulation. The administrator will be able to log into the website, view the data more visually, understand the course of the data more easily and edit his own profile if he wants.
# 1.3	Referances

IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements  Specifications,
http://cengproject.cankaya.edu.tr/wpcontent/uploads/sites/10/2017/10/SRS_Simulacrum_2ndEd.pdf

# 2	OVERALL DESCRIPTION

# 2.1	Product Perspective

Creating an extremely simple to use Admin page that can better describe the data with charts and graphs.
# 2.2	Assumptions and Dependencies

•	A new admin record can be created.
•	If the admin has forgotten his/her password, he/she can get the new a password.
•	If the admin wants, he/she can view her profile.

# 3	REQUIREMENTS SPECIFICATION

# 3.1	External Interface Requirements
For this website, mysql or mssql will be used. There will be two tables in the database for both admin input data and for recording data to be observed. Angular CLI, Asp.Net Core Mvc3.1 or Asp.Net will be used in software development. Database -> Theme -> Database Architecture will be based.

# 3.2	Functional Requirements

# 3.2.1	Login Function

•	Input: Admin's email and password.
•	Output: Error(The admin's email or password is incorrect.) or login.

# 3.2.2	Register Function

•	Input: Admin’s email, password, admin’s name, private question.
•	Output: Error(If there is space left to fill.) or create.

# 3.2.3	Forgot Password

•	Input: Admin’s email, private question.
•	Output: Error(Admin's email or admin's private question is wrong.) or create password.

# 3.2.4	Reset Password

•	Input: Admin’s old password, Admin’s new password(x2).
•	Output:Error(The new passwords are not the same or the old password is wrong.) or change.

# 4	Software System Attributes

# 4.1	Portability

•	This website can be run on localhost or on a remote computer.
•	C #, javascript, typescript libraries required for the operation of the website must be installed.
•	Mysql or Mssql must be installed to communicate with the database.

# 4.2	Usability

•	After logging into the website, the current status of the data can be viewed from the charts and graphs on the home page.
•	After logging into the website, the profile can be changed from the login screen if desired.

# 4.3	Adaptability

•	Since the data are received from the moment the website is run, the data will be adaptable.  

# 4.4	Scalability

•	There is no scalability requirement as admins will see the same data graphics when they log in.









