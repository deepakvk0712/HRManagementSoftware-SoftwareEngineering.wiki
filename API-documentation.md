
# SE_Project



<!--- If we have only one group/collection, then no need for the "ungrouped" heading -->


## Variables

| Key | Value | Type |
| --- | ------|-------------|
| token |  |  |
| variable_key |  |  |



## Endpoints

* [User](#user)
    1. [Register User by HR](#1-register-user-by-hr)
        * [Register User by HR](#i-example-request-register-user-by-hr)
    1. [Login](#2-login)
        * [Login](#i-example-request-login)
    1. [Get Profile](#3-get-profile)
        * [Get Profile](#i-example-request-get-profile)
    1. [Update Profile](#4-update-profile)
        * [Update Profile](#i-example-request-update-profile)
    1. [UpdateEmployeeInfo](#5-updateemployeeinfo)
    1. [UpdateEmployeeBankingInfo](#6-updateemployeebankinginfo)
* [Settings](#settings)
    1. [Change Password](#1-change-password)
        * [Change Password](#i-example-request-change-password)
* [Paychecks](#paychecks)
    1. [Get All Paychecks of an employee](#1-get-all-paychecks-of-an-employee)
        * [Get All Paychecks of an employee without param](#i-example-request-get-all-paychecks-of-an-employee-without-param)
        * [Get All Paychecks of an employee with param](#ii-example-request-get-all-paychecks-of-an-employee-with-param)
    1. [Update Salary](#2-update-salary)
        * [Update Salary](#i-example-request-update-salary)
* [Notification](#notification)
    1. [Send notification](#1-send-notification)
        * [Send Notification](#i-example-request-send-notification)
    1. [Mark Notification as read](#2-mark-notification-as-read)
        * [Mark Notification as read](#i-example-request-mark-notification-as-read)
    1. [Get Team Members by Business Unit](#3-get-team-members-by-business-unit)
        * [Get Team Members by Business Unit](#i-example-request-get-team-members-by-business-unit)
* [Leave Management](#leave-management)
    1. [Apply Leave](#1-apply-leave)
        * [Apply Leave](#i-example-request-apply-leave)
* [Training](#training)
    1. [Get Training](#1-get-training)
        * [If training is not done](#i-example-request-if-training-is-not-done)
        * [Training completed](#ii-example-request-training-completed)
    1. [Send answers](#2-send-answers)
        * [Send answers](#i-example-request-send-answers)
* [Dashboard](#dashboard)
    1. [Get Dashboard](#1-get-dashboard)
        * [Get Dashboard](#i-example-request-get-dashboard)
* [Attendance](#attendance)
    1. [startWorking](#1-startworking)
    1. [stopWorking](#2-stopworking)
    1. [getSchedule](#3-getschedule)
    1. [setSchedule](#4-setschedule)
    1. [deleteSchedule](#5-deleteschedule)
    1. [getWeekWork](#6-getweekwork)
    1. [getTodayWork](#7-gettodaywork)
    1. [getWorkingDetails](#8-getworkingdetails)
    1. [setHoliday](#9-setholiday)
    1. [insertWorkingRecord](#10-insertworkingrecord)
    1. [insertTodayWorkingHours](#11-inserttodayworkinghours)
* [Resignation](#resignation)
    1. [InsertFeedback](#1-insertfeedback)

--------



## User



### 1. Register User by HR



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/users/registerHR
```



***Body:***

```js        
{
    "firstName": "Sushmita",
    "lastName": "Ds",
    "businessUnit": "HR",
    "managerId": 50,
    "title": "SWE",
    "type": "deve",
    "grade": "6A",
    "location": "Bangalore",
    "country": "India",
    "personalEmail": "tejasdharmastala@ufl.edu",
    "isHR": true,
    "isManager": true
}
```



***More example Requests/Responses:***


#### I. Example Request: Register User by HR


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY0NjM0MTg0MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.BdseTglejTCQKp0uYP3PwSzQHEfpafJaJFnXTdtsq7s |  |



***Body:***

```js        
{
    "firstName": "Alex",
    "lastName": "Ds",
    "businessUnit": "HR",
    "managerId": 50,
    "title": "SWE",
    "type": "deve",
    "grade": "6A",
    "location": "Bangalore",
    "country": "India",
    "personalEmail": "tejas@live.com",
    "isHR": true,
    "isManager": false
}
```



#### I. Example Response: Register User by HR
```js
{
    "error": "",
    "msg": "Employee record created",
    "data": "{\"email\":\"tejas3@hrtools.com\",\"password\":\"trANRDPuYQ2qzT\"}"
}
```


***Status Code:*** 201

<br>



### 2. Login



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/login
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6InRlamFzMUBocnRvb2xzLmNvbSIsIlN0YW5kYXJkQ2xhaW0iOnsiZXhwIjoxNjQ1NzE3NzA1LCJpc3MiOiJMb2dpbiJ9LCJSb2xlIjo2fQ.4qGuQ8rFKCqpoiheFYDPWxmEED6p1M53QMP5XFDkY8s |  |



***Body:***

```js        
{
    "email": "dstejas191@hrtools.com",
    "password": "123"
}
```



***More example Requests/Responses:***


#### I. Example Request: Login


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6InRlamFzMUBocnRvb2xzLmNvbSIsIlN0YW5kYXJkQ2xhaW0iOnsiZXhwIjoxNjQ1NzE3NzA1LCJpc3MiOiJMb2dpbiJ9LCJSb2xlIjo2fQ.4qGuQ8rFKCqpoiheFYDPWxmEED6p1M53QMP5XFDkY8s |  |



***Body:***

```js        
{
    "email": "dstejas191@hrtools.com",
    "password": "123"
}
```



#### I. Example Response: Login
```js
{
    "error": "",
    "msg": "Logged in successfully",
    "data": "{\"accessToken\":\"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY0NjM0MTg0MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.BdseTglejTCQKp0uYP3PwSzQHEfpafJaJFnXTdtsq7s\",\"firstLogin\":false}"
}
```


***Status Code:*** 201

<br>



### 3. Get Profile



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/users/profile
```



***More example Requests/Responses:***


#### I. Example Request: Get Profile



***Body: None***



#### I. Example Response: Get Profile
```js
{
    "error": "",
    "msg": "",
    "data": "{\"firstName\":\"Tej\",\"lastName\":\"Dharm\",\"title\":\"softw\",\"aboutMe\":\"student\",\"productivityScore\":70,\"managerName\":\"\",\"teamMembers\":[{\"name\":\"Sushmita Ds\",\"emailID\":\"ssubramanyajaval1@hrtools.com\",\"employeeID\":40},{\"name\":\"Sushmita Ds\",\"emailID\":\"ssubramanyajaval2@hrtools.com\",\"employeeID\":41},{\"name\":\"Tejas Ds\",\"emailID\":\"tejas1@hrtools.com\",\"employeeID\":37},{\"name\":\"Tejas Ds\",\"emailID\":\"tejas2@hrtools.com\",\"employeeID\":38}],\"businessUnit\":\"HR\"}"
}
```


***Status Code:*** 201

<br>



### 4. Update Profile



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: http://localhost:8080/users/profile
```



***Body:***

```js        
{
    "firstName": "Tej",
	"lastName": "Dharm",
	"title": "softw",
	"aboutMe": "student"
}
```



***More example Requests/Responses:***


#### I. Example Request: Update Profile


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY0NjM0MzAzMywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.IleU9O9fTECyLcrKyPD8ahISOjcoifEBKIz0kHrv9LM |  |



***Body:***

```js        
{
    "firstName": "Tej",
	"lastName": "Dharm",
	"title": "softw",
	"aboutMe": "student"
}
```



#### I. Example Response: Update Profile
```js
{
    "error": "",
    "msg": "Details updated successfully",
    "data": ""
}
```


***Status Code:*** 201

<br>



### 5. UpdateEmployeeInfo


The path of this API is : register/UpdateEmployeeInfo1

To use this API, information needed will be user's input information, including:

```
DriversLicense
SSN
StateID
Address
Phone
AlternateEmails
FirstName"
LastName"
Gender
DateOfBirth
Race
Ethnicity
Citizenship
Nationality
Pronouns

```

And it will also update the updating time automatically

if succeed, it will return a message "Employee record updated" in "msg", else it will return corresponding error message


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/users/UpdateEmployeeInfo1
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "DriversLicense": "abcdefg",
    "SSN": "45678942",
	"StateID":"cn123456798",
	"Address":"4915 SW 14th Pl",
	"Phone":"3528883848",
    "AlternateEmails":"weizihan@ufl.edu",
	"FirstName":"Zihan",
	"LastName":"Wei",
	"Gender":"Male",
	"DateOfBirth":"05/03/1998",
	"Race":"Asian",
	"Ethnicity":"Han",
	"Citizenship":"Chinese",
	"Nationality":"China",
	"Pronouns":"Alex"
}
```



### 6. UpdateEmployeeBankingInfo


The path of this API is : register/UpdateEmployeeInfo2

Information needed are user's input, including:

```
RoutingNumber
AccountNumber
Bank

```

Updating time will also automatically be updated.

if succeed, it will return a message "Employee banking info updated" in "msg" field, else it will return corresponding error message


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/users/UpdateEmployeeInfo2
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "RoutingNumber": "123",
    "AccountNumber": "456",
    "Bank": "BOA"
}
```



## Settings



### 1. Change Password



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: http://localhost:8080/settings/resetPassword
```



***Body:***

```js        
{
    "email": "dstejas191@hrtools.com",
    "oldPassword": "123",
    "newPassword": "456"
}
```



***More example Requests/Responses:***


#### I. Example Request: Change Password


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY0NjM0MzAzMywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.IleU9O9fTECyLcrKyPD8ahISOjcoifEBKIz0kHrv9LM |  |



***Body:***

```js        
{
    "email": "dstejas191@hrtools.com",
    "oldPassword": "123",
    "newPassword": "123"
}
```



#### I. Example Response: Change Password
```js
{
    "error": "",
    "msg": "Password updated successfully",
    "data": ""
}
```


***Status Code:*** 201

<br>



## Paychecks



### 1. Get All Paychecks of an employee



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/paycheck/
```



***More example Requests/Responses:***


#### I. Example Request: Get All Paychecks of an employee without param



***Body: None***



#### I. Example Response: Get All Paychecks of an employee without param
```js
{
    "error": "",
    "msg": "",
    "data": "{\"paychecks\":[],\"isManager\":true,\"teamSalaries\":[{\"employeeName\":\"Sushmitha  J\",\"employeeID\":\"55\",\"checkDate\":\"2022-04-04T00:00:00Z\",\"payBeginDate\":\"2022-03-01T00:00:00Z\",\"payEndDate\":\"2022-03-31T00:00:00Z\",\"amountPaid\":100},{\"employeeName\":\"Alex  W\",\"employeeID\":\"56\",\"checkDate\":\"2022-04-04T00:00:00Z\",\"payBeginDate\":\"2022-03-01T00:00:00Z\",\"payEndDate\":\"2022-03-31T00:00:00Z\",\"amountPaid\":100},{\"employeeName\":\"Tejas Sridhar\",\"employeeID\":\"57\",\"checkDate\":\"2022-04-04T00:00:00Z\",\"payBeginDate\":\"2022-03-01T00:00:00Z\",\"payEndDate\":\"2022-03-31T00:00:00Z\",\"amountPaid\":100}]}"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Get All Paychecks of an employee with param



***Query:***

| Key | Value | Description |
| --- | ------|-------------|
| startDate | 2022-03-01 |  |
| endDate | 2022-03-13 |  |



***Body: None***



#### II. Example Response: Get All Paychecks of an employee with param
```js
{
    "error": "",
    "msg": "",
    "data": "{\"paychecks\":[],\"isManager\":true,\"teamSalaries\":[{\"employeeName\":\"Sushmitha  J\",\"employeeID\":\"55\",\"checkDate\":\"2022-03-04T00:00:00Z\",\"payBeginDate\":\"2022-02-01T00:00:00Z\",\"payEndDate\":\"2022-02-28T00:00:00Z\",\"amountPaid\":100},{\"employeeName\":\"Alex  W\",\"employeeID\":\"56\",\"checkDate\":\"2022-03-04T00:00:00Z\",\"payBeginDate\":\"2022-02-01T00:00:00Z\",\"payEndDate\":\"2022-02-28T00:00:00Z\",\"amountPaid\":100},{\"employeeName\":\"Tejas Sridhar\",\"employeeID\":\"57\",\"checkDate\":\"2022-03-04T00:00:00Z\",\"payBeginDate\":\"2022-02-01T00:00:00Z\",\"payEndDate\":\"2022-02-28T00:00:00Z\",\"amountPaid\":100}]}"
}
```


***Status Code:*** 200

<br>



### 2. Update Salary



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: http://localhost:8080/paycheck/updateSalary
```



***Body:***

```js        
{
    "employeeID": 58,
    "newSalary": 69000
}
```



***More example Requests/Responses:***


#### I. Example Request: Update Salary



***Body:***

```js        
{
    "employeeID": 58,
    "newSalary": 69000
}
```



#### I. Example Response: Update Salary
```js
{
    "error": "",
    "msg": "Salary updated successfully",
    "data": ""
}
```


***Status Code:*** 200

<br>



## Notification



### 1. Send notification



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/notify/
```



***Body:***

```js        
{
    "receiver": "vkashyapdeepak1@hrtools.com",
    "message": "this is a test message"
}
```



***More example Requests/Responses:***


#### I. Example Request: Send Notification



***Body:***

```js        
{
    "receiver": "vkashyapdeepak1@hrtools.com",
    "message": "this is a test message"
}
```



#### I. Example Response: Send Notification
```js
{
    "error": "",
    "msg": "Notified successfully",
    "data": ""
}
```


***Status Code:*** 201

<br>



### 2. Mark Notification as read



***Endpoint:***

```bash
Method: PUT
Type: 
URL: http://localhost:8080/notify/markRead
```



***Query params:***

| Key | Value | Description |
| --- | ------|-------------|
| id | 35 |  |



***More example Requests/Responses:***


#### I. Example Request: Mark Notification as read



***Query:***

| Key | Value | Description |
| --- | ------|-------------|
| id | 35 |  |



***Body: None***



#### I. Example Response: Mark Notification as read
```js
{
    "error": "",
    "msg": "Mark as read",
    "data": ""
}
```


***Status Code:*** 200

<br>



### 3. Get Team Members by Business Unit



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/notify/teamMembers
```



***Query params:***

| Key | Value | Description |
| --- | ------|-------------|
| businessUnit | Management |  |



***More example Requests/Responses:***


#### I. Example Request: Get Team Members by Business Unit



***Query:***

| Key | Value | Description |
| --- | ------|-------------|
| businessUnit | Management |  |



***Body: None***



#### I. Example Response: Get Team Members by Business Unit
```js
{
    "error": "",
    "msg": "",
    "data": "{\"teamMembers\":[{\"name\":\"Deepak Kashyap\",\"emailID\":\"vkashyapdeepak1@hrtools.com\",\"employeeID\":54},{\"name\":\"Sushmitha  J\",\"emailID\":\"vkashyapdeepak2@hrtools.com\",\"employeeID\":55},{\"name\":\"Alex  W\",\"emailID\":\"vkashyapdeepak3@hrtools.com\",\"employeeID\":56},{\"name\":\"Tejas Sridhar\",\"emailID\":\"vkashyapdeepak4@hrtools.com\",\"employeeID\":57}]}"
}
```


***Status Code:*** 200

<br>



## Leave Management



### 1. Apply Leave



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/leave/apply
```



***Body:***

```js        
{
    "reason": "test reason",
    "subject": "test subject",
    "leaveType": "Paid Leave",
    "startDate": "2022-02-01",
    "endDate": "2022-02-03"
}
```



***More example Requests/Responses:***


#### I. Example Request: Apply Leave



***Body:***

```js        
{
    "reason": "test reason",
    "subject": "test subject",
    "leaveType": "Paid Leave",
    "startDate": "2022-02-01",
    "endDate": "2022-02-03"
}
```



#### I. Example Response: Apply Leave
```js
{
    "error": "",
    "msg": "Leave applied",
    "data": ""
}
```


***Status Code:*** 201

<br>



## Training



### 1. Get Training



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/training/
```



***More example Requests/Responses:***


#### I. Example Request: If training is not done



***Body: None***



#### I. Example Response: If training is not done
```js
{
    "error": "",
    "msg": "",
    "data": "{\"trainingCompleted\":false,\"score\":-1}"
}
```


***Status Code:*** 200

<br>



#### II. Example Request: Training completed



***Body: None***



#### II. Example Response: Training completed
```js
{
    "error": "",
    "msg": "",
    "data": "{\"trainingCompleted\":true,\"score\":6}"
}
```


***Status Code:*** 200

<br>



### 2. Send answers



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/training/send
```



***Body:***

```js        
{
    "questionOne": 3,
    "questionTwo": 3,
    "questionThree": 2,
    "questionFour": 2,
    "questionFive": 3,
    "questionSix": 1,
    "questionSeven": 2,
    "questionEight": 3,
    "questionNine": 4,
    "questionTen": 4
}
```



***More example Requests/Responses:***


#### I. Example Request: Send answers



***Body:***

```js        
{
    "questionOne": 3,
    "questionTwo": 3,
    "questionThree": 2,
    "questionFour": 2,
    "questionFive": 3,
    "questionSix": 1,
    "questionSeven": 2,
    "questionEight": 3,
    "questionNine": 4,
    "questionTen": 4
}
```



#### I. Example Response: Send answers
```js
{
    "error": "",
    "msg": "",
    "data": "{\"score\":6}"
}
```


***Status Code:*** 201

<br>



## Dashboard



### 1. Get Dashboard



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/dashboard/
```



***More example Requests/Responses:***


#### I. Example Request: Get Dashboard



***Body: None***



#### I. Example Response: Get Dashboard
```js
{
    "error": "",
    "msg": "",
    "data": "{\"accountType\":7,\"username\":\"dstejas191\",\"isManager\":true,\"isHR\":true,\"isOnboard\":false,\"isFinance\":false,\"teamMembers\":[{\"name\":\"Alex Ds\",\"emailID\":\"tejas3@hrtools.com\",\"employeeID\":39},{\"name\":\"Sushmita Ds\",\"emailID\":\"ssubramanyajaval1@hrtools.com\",\"employeeID\":40},{\"name\":\"Sushmita Ds\",\"emailID\":\"ssubramanyajaval2@hrtools.com\",\"employeeID\":41},{\"name\":\"Tejas Ds\",\"emailID\":\"tejas1@hrtools.com\",\"employeeID\":37},{\"name\":\"Tejas Ds\",\"emailID\":\"tejas2@hrtools.com\",\"employeeID\":38}],\"businessUnits\":[\"HR\",\"Management\",\"Dui\",\"Marketing\"],\"messages\":[{\"sender\":\"vkashyapdeepak4@hrtools.com\",\"message\":\"ggg\",\"messageID\":3},{\"sender\":\"vkashyapdeepak4@hrtools.com\",\"message\":\"hhh\",\"messageID\":4},{\"sender\":\"vkashyapdeepak4@hrtools.com\",\"message\":\"iii\",\"messageID\":5}],\"paidLeaves\":8,\"unpaidLeaves\":7}"
}
```


***Status Code:*** 200

<br>



## Attendance



### 1. startWorking


User start working by calling this API, user can only request once in every 3 hours.

If succeed, it will return "Start working!" in "msg" field and the current time in "data" field, else it will return the corresponding errors in "msg".


***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/working/startWorking
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



### 2. stopWorking


User will call this API when go off work, user can only request once in every 3 hours and after user has called the "startWorking" API.

If succeed, it will return "Leave work at: 'current time' " in "msg", else it will return the corresponding errors in "msg".


***Endpoint:***

```bash
Method: POST
Type: 
URL: http://localhost:8080/working/stopWorking
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



### 3. getSchedule


This API will return "Success!" in "msg" field and all the users schedule in "data" field. (User must log in first to use this)

"data" field example:

 {            "ID": 2,           

  "EmployeeID": 34,            

"ScheduleTitle": "develop part 3 ",            

"ScheduleContent": "++++By tomorrow 3:00 PM++++++"        

}


***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/working/getSchedule
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



### 4. setSchedule


To add a new schedule, the API will need : "ScheduleTitle" and "ScheduleContent", if success, it will return "Schedule added!" in "msg" field and the title and the content of the schedule in the "data" field. (User must log in first to use this)


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/working/setSchedule
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "ScheduleTitle": "develop part 3 ",
    "ScheduleContent": "++++By tomorrow 3:00 PM++++++"
}
```



### 5. deleteSchedule


The schedule's id "ID" will be needed to delete a schedule record. If success, it will return "Schedule deleted!" in "msg".


***Endpoint:***

```bash
Method: DELETE
Type: RAW
URL: http://localhost:8080/working/delSchedule
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTcwNjM1NDI2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.6iERj5g1bQxdTBQ-VVeYY1SFjXEo87oMHo9pWOFRtDk |  |



***Body:***

```js        
{
    "ID":3
}
```



### 6. getWeekWork


Users need to login first to use this API and it will return a map object (map\[string\] int) back in JSON format in the "data" field , contains:

(1)total working hours of this week

(2-8)working hours from Monday to Sunday

And the result is in random order (not from Monday to Friday ).

Example result:

{

"error": "",

"msg": "Working detail of this week",

"data":

{ "Friday": 8,

"Monday": 8,

"Saturday": 0,

"Sunday": 0,

"Thursday": 8,

"TotalHours": 40,

"Tuesday": 8,

"Wednesday": 8

}

}


***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/working/getWeekWork
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



### 7. getTodayWork


User need to login first to use this API, and it will return

(1)Total hours worked today

(2)Regular hours of today

(3)Overtime of today

in the "data" field (float, and the order of those 3 is random) (You don't need to provide the time as the system will use it's own time )

Example:

{

"error": "",

"msg": "Today's Total hour of working:",

"data":

{

"Overtime": 1,

"RegularHours": 8,

"TotalHour": 9  
}

}


***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost:8080/working/getTodayWork
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



### 8. getWorkingDetails


To use this API, you need to provide a start date and a end date with the following format: "**2022-03-30"**

The start date must before the end date otherwise the API will indicate this error (And couldn't be same day, if you want to view today's detail, use the "**getTodayWork**" API).

The following example shows what the API will return :

{

"startDate": "2022-03-01T08:00:00-04:00",

"endDate": "2022-04-01T17:00:00-04:00",

"totaldays": 31,

"holidays": 5,

"presentDays": 5,

"absentDays": 21,

"averageWorkHour": 7.4,

"totalWorkHour": 37,

"totalRegularHour": 21,

"totalOvertimeHour": 16

}

And the way it calculate those metrics is :

(1)If the employee works at holiday(Weekend + holiday manually assigned), the total hours work at those days will be counted as overtime.

(2)For regular days, employee must work 8 hours a day before the rest hours can be counted as overwork, despite the start & end time, hours worked exceeding 8 hours will be counted as overtime.

(3) Average Work hour = total work hour / present days

(4) absentDays := totalDays - presentDays - holidays (work at holidays can make up for abscent days)


***Endpoint:***

```bash
Method: GET
Type: RAW
URL: http://localhost:8080/working/getWorkingDetails
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "StartDate": "2022-03-31",
    "EndDate": "2022-04-05"
}
```



### 9. setHoliday


You need to provide the date of the holiday in this format : **2022-07-04T00:00:00Z** or **2022-07-04T00:00:00-04:00** (Z use UTC by default)

, you can also provide comment for that holiday. One holiday can only be added once.

What will return :

{

"error": "",    

"msg": "Holiday added!",    

"data": "2022-07-04 00:00:00 -0400 EDT Independent Day"

}

or

{

"error": "Internal Server Error. Please try again.",

"msg": "",

"data": ""

}


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/working/setHolidays
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "date": "2022-01-17T00:00:00-04:00",
    "comment": "Martin Luther King Day"
}
```



### 10. insertWorkingRecord


**If you don't want provide dates in this format and only want to add today's working record, use the API below (insertTodayWorkingHours)**

To use this API, user must first log in (to have token in the request header) and you need to provide a start date and the start & end time with the following format: "2022-04-05" / "09:35" (By default, it will use EDT)  

If success, it will return as follows:

{

"error": "",

"msg": "Record added!",

"data": "Employee 34 Start working at : 2022-04-02 09:00:00 +0000 EDT Leave at : 2022-04-02 17:00:00 +0000 EDT"

}


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/working/insertWorkingRecord
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "Date": "2022-01-01",
    "StartTime": "09:35",
    "EndTime": "17:05"
}
```



### 11. insertTodayWorkingHours


Log in first and provide 2 numbers (start hour and end hour of today), if success, what will return will be the same as what returned above (**insertWorkingRecord**)


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/working/insertTodayWorkingHours
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "startHour": "9",
    "endHour": "17"
}
```



## Resignation



### 1. InsertFeedback


**Max length** of the Feedback text is **255**

The API will take the **resign date** as **String,** so it can be any format (xx/xx/xxxx or xxxx-xx-xx both can do).

q1\~q5 are **int**

It will also set the "is_resigned" field in table users as true

The returned things:

{    

"error": "",    

"msg": "Feedback added!",    

"data": "ID: 34 Name: Tej Dharm"

}


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8080/resign/insertFeedback
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Authorization | Bearer  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJFbWFpbCI6ImRzdGVqYXMxOTFAaHJ0b29scy5jb20iLCJTdGFuZGFyZENsYWltIjp7ImV4cCI6MTY1NDcwMTg2MywiaXNzIjoiTG9naW4ifSwiUm9sZSI6N30.jOH-ukfC09X0hjMSJsywpspU2GiP2_whAmLRlfRVVpM |  |



***Body:***

```js        
{
    "q1": 5,
    "q2": 5,
    "q3": 5,
    "q4": 5,
    "q5": 5,
    "feedback" : "This company sucks!",
    "resigndate" : "04/19/2022"
}
```



---
[Back to top](#se_project)

>Generated at 2022-04-19 18:46:11 by [docgen](https://github.com/thedevsaddam/docgen)
