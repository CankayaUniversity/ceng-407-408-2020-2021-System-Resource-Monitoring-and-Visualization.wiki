# 1. INTRODUCTION
This test plan creates the test processes to be applied for the System Resource Monitoring and Visualization system. This document contains details about features and test scenarios that will and will not be tested.
## 1.1 Version Control
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/Version.png)
## 1.2 Overview
This document is intended to test the functionality of the website pages and check whether the   project fulfills the requirements specified in the SRS and SDD phases.
## 1.3 Scope
This document covers all login, registration, password reset, forgot user password and what it can do after login. Each page and its functions will be examined in detail. This document describes test cases as pass/fail design. The purpose of the document explains what to test and how to test it.
## 1.4 Terminology
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/Terminology.png)
# 2. FEATURES TO BE TESTED
## 2.1 Home Page (HP)
Users enter an email and password. Then clicking the Login button. After clicking the login button, you will be redirected to the home page if the email and password are correct.
## 2.2 Register Page (RP)
Users enter an his/her names, emails, private question and passwords. Then clicking the Register button, and the account successfully created.
## 2.3 Forgot Password (FP)
Users enter an his/her email and private question. Then clicking the Recover Password button, will be redirected to the Reset Password page. 
## 2.4 Reset Password (RP)
Users enter an his/her email and password(x2). Then clicking the Reset button, will be redirect to the Home Page.
## 2.5 After Login Home Page(ALHP)
On this page, users can see the data of their virtual machines. If desired, a new virtual machine can be opened with the Open VM button.
# 3 FEATURES NOT TO BE TESTED
Technical studies on the hardware of the device to be connected will not be tested.
# 4 ITEM PASS/FAIL CRITERIA
Describe the general rule to use to decide when a test case passes and when it fails.
## 4.1 Exit Criteria
Describe under what conditions the testing of the product is considered successful.  Some examples are:
* 100% of the test cases are executed
* 95% of the test cases passed
* All High and Medium Priority test cases passed
# 5 REFERENCES
 SRS
 SDD
# 6 TEST DESIGN SPECIFICATIONS
## 6.1 Home Page (HP)
### 6.1.1 Subfeatures to be tested
#### 6.1.1.1 Login (HP.Login_BTN)
The Login button directs to the After Login Home Page.
#### 6.1.1.2 Register (HP.Register_BTN)
The Register button directs to the Register Page.
### 6.1.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/HP.png)
## 6.2 Register Page (RP)
### 6.2.1 Subfeatures to be tested
#### 6.2.1.1 Register (RP.Register_BTN)
The Register button creates a new account.
#### 6.2.1.2 Login (RP.Login_BTN)
The Login button directs to the Home Page.
### 6.2.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/RP.png)
## 6.3 Forgot Password (FP)
### 6.3.1 Subfeatures to be tested
#### 6.3.1.1 Recovery Password (FP.RP_BTN)
The Recovery Password button directs to the Reset Password Page.
#### 6.3.1.2 Back to Login (FP.BL_BTN)
The Back to Login button directs to the Home Page.
### 6.3.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/FP.png)
## 6.4 Reset Password (RP)
### 6.4.1 Subfeatures to be tested
#### 6.4.1.1 Reset (RP.Reset_BTN)
The Reset button user’s password will create new user password.
#### 6.4.1.2 Back to Login (RP.BL_BTN)
The Back to Login button directs to the Home Page.
### 6.4.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/RP2.png)
## 6.5 After Login Home Page (ALHP)
### 6.5.1 Subfeatures to be tested
#### 6.5.1.1 Open VM (ALHP.OVM_BTN)
Open VM button open new virtual machine on server.
#### 6.5.1.2 Dark (ALHP.Dark_BTN)
The Dark button turns off After Login Home Page to dark.
#### 6.5.1.3 Logout (ALHP.LO_BTN)
The Logout button logs the user out of the system.
### 6.5.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-System-Resource-Monitoring-and-Visualization/blob/main/docs/ALHP.png)