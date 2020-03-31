# **Title**
  Students Tutoring service Application facilitates students to register for the service, enroll for the class and schedule the classes.

# * **URL**

  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/

## * **Method: printAllStudents**

    GET 

### *  **URL Params**

   <_None_> `
### * **Data Params**

  <None_>
### * **Success Response:**
    * **Code:** 200 <br />
    **Record Added succesfully** `{ # rows Added }`
 
###  * **Error Response:**
	 <None>

### * **Sample Call:**
Postman 

GET  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/printAllStudents

CURL 

 <curl http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/printAllStudents> 
  
### * **Sample Output:**

<List of all Students:>

1, Sam, Samuel, sam@sam.com, 4085551212

2, Pam, Jones, pam@jones.com, 4085552222

3, Tommy, Ubando, tommy@ubando.com, 6505551212



## * **Method: printStudentsByLastName**
    GET     
 ### *  **URL Params**
 
   **Required:**
  
  "lastName":"[String]" 

### * **Data Params**
	<None>

### * **Success Response:**
  
    * **Code:** 200 <br />
    **List Of All the Students** `{ Student Record }`
 
### * **Error Response:**

    * **Code:** 404 UNAUTHORIZED <br />
    **Content:** `{ error : "Record Not Found" }`

  
### * **Sample Call:**
PostMan 
GET   http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getStudentsByLastname?lastName=Ubando

CURL  
 <_curl  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getStudentsByLastname?lastName=Ubando_> 

###  * **Sample Output **
	< **List Of All the Students** `{ 3, Tommy, Ubando, tommy@ubando.com, 650-555-1212,  }`>


##   * **Method: Register Student**
  
  POST 
  
### *  **URL Params**

	<none>
   
###* **Data Params**
Postman 
PUT http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/RegisterStudent

Body raw JSON
{
	"firstName":"[String]",
	"lastName":"[String]",
	"email":"[String format $#@$#.com]",
	"phoneNumber":"[String format ###-###-####]"
}
###* **Success Response:**
    * **Code:** 200 <br />
    ** "Rows updated:"** `{ Student Record }`
 
###* **Error Response:**
    * **Code:** 409 <br />
     **Content:** `{ error : " You are already registered, Please enroll for the class " }`


  * **Code:** 409 Conflict <br />
    **Content:** `{ error : "You are already registered, Please enroll for the class" }`

###* **Sample Call:**
Postman 

PUT http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/RegisterStudent

Body raw JSON
{
	"firstName":"Tommy21",
	"lastName":"Scott",
	"email":"tommy1@scott.com",
	"phoneNumber":"408-555-1212"
}

CURL

  <curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Jack\", \"lastName\": \"Smith\", \"email\":\"jacksmith@gmail.com\", \"phoneNumber\":\"408-555-2323\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/registerStudent "> 


## * **Method: resgisterForClass**
  
 POST 
  
### *  **URL Params**
None
### * **Data Params**
Body raw JSON
{
  “studentId”:[Integer],
  “subjectId”:[Integer]
}
  
### * **Success Response:**
  	 **Code:** 200 <br />
 	 **Record Added succesfully** `{ Rows updated: 1}`
 ### * **Error Response:**
	 **Code:** 409 Conflict <br />
 	 **Content:** `{ error : "You have enrolled for this class" }`

	 **Code:** 424Failed Dependency <br />
	 **Content:** `{ error : " Student is not registered Please Register" }`

	 **Code:** 424Failed Dependency <br />
	    **Content:** `{ error : " Subject is not offered  (prints list of all subjects)
		1, Math , 2, Science, 3, Language, ….." }`


### * **Sample Call:**
Postman

POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/enrollInClass
Body raw JSON
{
  “studentId”:”1”,
  “subjectId”:”2”
}

CURL
  < curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"1\", \"subjectId\": \"1\"}"  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/enrollInClass_> 


##  * **Method: scheduleMeeting**
  
 POST 
  
### *  **URL Params**

### * **Data Params** raw JSON
	{"studentId":[integer],
	"subjectId":[integer],
	"date":[String format mm/dd/yyyy],
	"time":[String format HH:MM]
        }
  
### * **Success Response:**
    * **Code:** 200 <br />
    **Record Added succesfully** `{ Meeting scheduled : 03/23/2000 at  5:30}`
 
### * **Error Response:**

	  * **Code:** 409 CONFLICT <br />
    	**Content:** `{ error : " You have scheduled this Meeting choose different time" }`
	* **Code:** 424Failed Dependency <br />
  	  **Content:** `{ error : " Student is not registered Please Register" }`
	* **Code:** 424Failed Dependency <br />
	    **Content:** `{ error : " Subject is not offered  (prints list of all subjects)
		1, Math , 2, Science, 3, Language, ….." }`
	* **Code:** 400 Bad Request <br />
  	  **Content:** `{ error : Please enter date as mm/dd/yyyy")
	* **Code:** 400 Bad Request <br />
   	 **Content:** `{ error : Please enter Time in 24 hour Format HH:MM")




  
### * **Sample Call:**
Postman

POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/scheduleMeeting

Body raw JSON
{"studentId":”1”,
	"subjectId":”1”,
	"date":”12/12/2020”,
	"time":”16:30”
}
CURL
  < curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"1\", \"subjectId\": \"1\", \"date\":\"23/03/2020\", \"time\":\"16:30\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/scheduleMeeting "


## * **Method getMeetingScheduleForStudent
 
GET
  
### *  **URL Params**
“studentId”=[integer]
  
### * **Success Response:**
    * **Code:** 200 <br />
    ** `{ List of all the meetings for a student}`
 
### * **Error Response:**

	  * **Code:** 400 Bad request <br />
    	**Content:** ‘{Record not found’}
	    
### * **Sample Call:**
Postman

GET http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getMeetingScheduleForStudent?studentId=1

CURL 

  < curl  “http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getMeetingScheduleForStudent?studentId=1”

