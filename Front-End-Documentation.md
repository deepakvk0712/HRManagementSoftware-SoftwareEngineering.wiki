# Login Page

Users can enter the username and password that are initially sent to their email address when an HR account holder registers the employee. Now on the first login, the user is redirected to the change password screen and is required to change the temporary password that is initially generated. After changing the password, the user is redirected to the login page. Now, the user can enter his user name and new password to log in to the HR management portal. 

If the user is a returning user (Not a first-time user), the user just needs to enter their username and password to log in to the HR management portal.

On entering the credentials successfully a new session is created for the user and the user is redirected to the landing page. 

### Login Successful

![login-successful](https://user-images.githubusercontent.com/90729944/164339608-7fb78dde-481c-4e10-adc3-71bd51a69eb8.gif)

# Change Password Page

First-time users are redirected to this page from the login page to change the temporary password that is initially sent to the user's email address. The change password page allows the user to change their passwords. Required fields for changing the password are:

* Username (The email ID present in the initial email sent to the user)
* Current Password
* New Password

### New User Login

![first-login](https://user-images.githubusercontent.com/90729944/164339257-cb9b5174-ab69-471d-8902-36ac6b5e557d.gif)

# Dashboard Page

The dashboard page is like the central hub of the user's account. It has quick links to apply for paid/unpaid leave or resign from the company. If the user is logging in for the first time and is yet to finish his/her onboarding process, the landing page will also contain two cards which on click show the onboarding form and financial form for the new employee to fill. These forms do not appear once they are submitted successfully. 

Additionally, if the account holder has HR account authorization, they will see an additional register employee card on the landing page. This card, on click, shows the form that takes all the information needed to register a new employee.

There is also a notification card on the landing page that shows any unread notifications the user may have from HR or a fellow team member. 

Let us now see each card/component in detail:

## Onboarding Form

The form allows the user to enter information that is required for onboarding an employee. This information is stored in the backend for company records. The new employees are required to provide this crucial information and this card will show up until the user submits the information successfully for the first time. It has the following required fields:

* First Name
* Last Name
* Mailing Address
* Alternate Email Address
* Drivers License Number
* Social Security Number
* State ID
* Gender
* Race
* Ethnicity
* Country of citizenship
* Nationality
* Mobile Number
* Preferred Pronouns
* Preferred Joining Date

### Onboarding Demo

![onboarding](https://user-images.githubusercontent.com/90729944/164340263-6973b6b7-4fb1-4939-86e5-47dd086714da.gif)

## Financial Form

The form allows the user to enter banking information that is needed for receiving salary and for tax purposes. This information is stored in the backend for company records. The new employees are required to provide this crucial information and this card will show up until the user submits the information successfully for the first time. It has the following required fields:

* Preferred Bank
* Routing Number
* Account Number

### Financial Demo

![financial](https://user-images.githubusercontent.com/90729944/164340480-8a9747be-4dd5-44df-b231-e54c49da2151.gif)

The following section talks about the quick link cards provided on the landing page that allows a user to quickly request a leave or resign from his/her position in the company. Let us look at each of them in detail below:

## Leave Information

This card displays the number of paid and unpaid leaves that the employee currently has. At the bottom of the card, there is a link to bring up a popup form to make a new leave request. This form has the following required fields:

* Subject (Summary of why the leave is being requested)
* Description (Details of why the leave is being requested)
* Start Date of the leave
* End Date of the leave
* Type of leave (Paid leave or Unpaid leave)

## Resignation

This card has a link at the bottom that brings up a popup form that allows the employee to resign from his/her position. This form has some exit questions and also asks the user to agree to some terms and conditions of the company. The exit questions include: 

* How much would you rate the training you were given?
* How Company helped your growth?
* Would you recommend a friend to join this company?
* How would you rate the product that is made at this company?
* How would you rate your time at this company?

The form also allows the employee to leave feedback and also any parting thoughts. There are three checkbox's that the employee needs to check before he/she can resign from their position. Finally, for legal purposes, the employee is asked to enter their full name and current date.

### Resignation Demo

![resignation](https://user-images.githubusercontent.com/90729944/164344567-1ecbcdc0-368a-4e58-b18d-7dd2f5451aaa.gif)

# Notification Component

Designed and developed a notification component that allows an HR authorized account to send a notification to any employee in any of the departments or a normal user or a manager authorized account to send notifications to their team members. There is also a provision to mark any message as read, once the user has gone through them allowing to reduce read messages from cluttering the screen.

This feature is vital as communication is crucial in any organization and helps to keep the workflow smooth and team members informed.

### Notification Component Demo

![notification](https://user-images.githubusercontent.com/90729944/164344227-f2169058-9e64-4488-aa09-47251df7feb4.gif)

## Register New Employee

This component is only available to an HR account. This component allows HR users to add new employee information to the database and create new profiles for the new employees. Once the HR submits the information of the new employee and furnishes their email ID, the employee receives an email with their user ID and a temporary password. Using this, the new employee can log in to the application for the first time.

### Register New Employee Demo

![register-employee](https://user-images.githubusercontent.com/90729944/164344918-855248c4-b0f8-4087-aedc-7b484f26ab79.gif)

# Profile Page

The profile page is very useful in any application where there are interactions between users. The profile page allows the user to update certain information as soon as there is some change. These changes are stored in the backend and are immediately available for the company to view. The profile page allows the users to check the following information:

* Manager Name (Immediate manager in charge)
* Business unit (Business unit the user belongs to)
* Designation (Current designation of the user)
* Productivity score (Assigned by the company)
* Brief description about themselves
* Team members

The profile page allows the user to update the following information:

* First Name
* Last Name
* Phone Number
* Email Address
* Residential Address
* City
* State
* Zipcode
* Description of themselves

### Update Profile Information

![profile-update](https://user-images.githubusercontent.com/90729944/164341031-0448d3f2-2f9a-47f8-9492-c947a2657b25.gif)

# About Page

The about page shows information about the company, company policy, employee policy, core values, and mission statement of the organization. Clicking on the tabs on top of the carousel will take you to the respective page. The demonstration of the page is given below.

### About Page Demo

![about-page](https://user-images.githubusercontent.com/90729944/164341379-1b443cd0-ad12-465a-921b-dc4aafd1a1fb.gif)

# Attendance Page
There are two cards on the attendance page. The card on the left allows the user to clock the time that they have worked. For this the users are required to provide the following information: 

* Date (on which the attendance is being clocked)
* Start Time
* End Time

### Submit Hours Worked Demo

![submit-attendance](https://user-images.githubusercontent.com/90729944/164341701-769ff552-1047-43f1-a2fc-12f51132dd7b.gif)

The card on the right allows the user to get some of their on-work statistics like an average number of hours worked, the number of holidays availed, the number of days worked, the number of days absent, total hours of overtime, total hours of regular time. The user can view these stats by filtering using a "start date" and "end date".

### Filter Stats Based on Start and End Date Demo

![filter-stats](https://user-images.githubusercontent.com/90729944/164342074-17bdbd3b-9015-4523-a384-f53713264b34.gif)

# Payslip Page

This page displays the logged in employee's all pay checks. If the employee wants to filter the pay checks based on a particular start and end date then that option is also there. In the start date and end date filter the dates can be selected and only the pay checks that fall within this start and end date are filtered and only those payslips are displayed. Also only if the employee is a manager he can view the pay check of all the employees working under him in his team. This is visible only if that login is from a manager. The manager also has the feature to update the salary of any of his team members. Only if the login is from a manager then this option is available.

### Payslip Demo

![payslip](https://user-images.githubusercontent.com/90729944/164343612-45003946-990b-4ab5-ab53-2f5c4bdd9014.gif)

# Training Page

This section is for all employees to take up training where the employee is required to watch certain videos and should take a quiz after completing watching the training video. To pass this quiz a score of at least 7 is needed out of a possible 10. If the employee has already taken the quiz and got the score needed to pass the quiz then only the score is displayed. If the employee has not taken the quiz then the questions are given to select answers from the choices. Once the quiz is completed the score is calculated and displayed on the screen.

### Training Page Demo

![training](https://user-images.githubusercontent.com/90729944/164343910-e79e8cdc-fcb3-4a1b-9c98-7f74cd475eca.gif)

# Signout

Once the user has completed their intended task on the portal, they can log out of the application by clicking on the "sign out" button on the top right-hand corner of the screen, in the navigation bar. Upon clicking the "sign out" button, the user is signed out of the application and redirected to the login page.

### Signout Demo

![signout](https://user-images.githubusercontent.com/90729944/164345109-e9bfa66f-7cab-43a2-89a6-927075a59f29.gif)
