### **Software Requirements Specification (SRS)**

### 
***


# 1.    INTRODUCTION
# 1.1   Purpose

The purpose of this document is to describe a simulation called Simulacrum: Building a Website with Bootstrap. This website will be Admin panel simulation. The manager will be able to view the data in visual design.

# 1.2	Scope of the Project

Dealing with data is normally difficult. You get headaches when you work hard with numbers. This website will be an Admin-panel simulation. The admin will be able to log into the website, view the data more visually, and edit his/her own profile if he/she wants. 

# 1.3	Referances

IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements  Specifications,
http://cengproject.cankaya.edu.tr/wpcontent/uploads/sites/10/2017/10/SRS_Simulacrum_2ndEd.pdf

# 2.	OVERALL DESCRIPTION

# 2.1	Product Perspective

Dealing with numbers is difficult and troublesome. Often times, you miss the point you want to reach. Thanks to this website, your data will be presented to you visually in graphics. Thus, you will better catch the points you want to reach.

# 2.2	Assumptions and Dependencies

•	A new admin record can be created.
•	If the admin has forgotten his/her password, he/she can get the new a password.
•	If the admin wants, he/she can view her profile.

# 3.	REQUIREMENTS SPECIFICATION
# 3.1	External Interface Requirements
For this website, mysql or mssql will be used. There will be two tables in the database for both admin input data and for recording data to be observed. Angular CLI, Asp.Net Core Mvc3.1 or Asp.Net will be used in software development. Database -> Theme -> Database Architecture will be based.

# 3.2	Functional Requirements

# 3.2.1	Login Function
•	Input: Admin's email and password.
•	Output: Error or login.

# 3.2.2	Register Function

Input: Admin’s email, password, admin’s name, private question.
Output: Error or create.

# 3.2.3	Forgot Password

Input: Admin’s email, private question.
Output: Errot or create password.

# 3.2.4	Reset Password

Input: Admin’s password, new Admin’s password(x2).
Output:Error or change.

# 3.3	Software System Attributes

# 3.3.1	Portability

	This website can be run on localhost or on a remote computer.

# 3.3.2	Usability

After logging into the website, the current status of the data can be viewed from the charts and graphs on the home page.
After logging into the website, the profile can be changed from the login screen if desired.

# 3.3.3	Adaptability

Since the data is taken from the moment the website is run, if there is a disorder in the data, the graphics will also be distorted.  

# 3.3.4	Scalability

There is no scalability requirement as admins will see the same data graphics when they log in.> 
