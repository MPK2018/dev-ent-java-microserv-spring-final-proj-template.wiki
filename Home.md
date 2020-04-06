# **Title**
  Students Tutoring service Application facilitates students to register for the service, enroll for the class and schedule the classes.

# * **Project URL**

  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/

# * **Student API **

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

List of all Students:
StudentId   Name                                                Email                      		 Phone Number
1           Sam Samuel                                          new1@email.com          	5085552222
2           Pam Jones                                           pam@jones.com              	 4085552222
3           Tommy Ubando                                  tommy@ubando.com         	   6505551212
4           Tommy Scott                                        tommy@scott.com           	  6505551232
5           Pemmy Scott                                         Pemmy@scott.com          	   6505551232
9           Jack Smith                                            jacksmith@gmail.com        	 408-555-2323
14          John Jonson                                         Johntommy1@Jermy.com        408-555-1212
16          Tracy Jonson                                        Tracy@Jermy.com            	 408-555-1212
18          Tracy1 Jonson2                                      Tracy@Jermy.com       	  408-555-121


## * **Method: printStudentsByLastName**
 
   GET     
 
### *  **URL Params**
 
   **Required:**
  
  "lastName":"[String]" 

### * **Data Params**
	<None>

### * **Success Response:**
  
    * **Code:** 200 <br />

    **List Of All the Students** 
StudentId   Name                                            Email                       Phone Number
14          John Jonson                                         Johntommy1@Jermy.com        408-555-1212
16          Tracy Jonson                                        Tracy@Jermy.com             408-555-1212 `{ Student Record }`
 
### * **Error Response:**

    * **Code:** 404 UNAUTHORIZED <br />
    **Content:** `{ error : "Record Not Found" }`

  
### * **Sample Call:**
PostMan 
GET   http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getStudentsByLastname?lastName=Johnson

<CURL  “GET   http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getStudentsByLastname?lastName=Johnson”>

###  * **Sample Output **
StudentId   Name                                                Email                  	     Phone Number
14          John Jonson                                         Johntommy1@Jermy.com        408-555-1212
16          Tracy Jonson                                        Tracy@Jermy.com         	    408-555-1212


##   * **Method: Register Student**
  
  	POST 
  
	### *  **URL Params**

	<none>
   
	###* **Data Params**
Postman 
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
 
  * **Code:** 409 Conflict <br />
    **Content:** `{ error: "You are already registered, Please enroll for the class" }`

###* **Sample Call:**
Postman 

POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/RegisterStudent

Body raw JSON
{
	"firstName":"Tommy21",
	"lastName":"Scott",
	"email":"tommy1@scott.com",
	"phoneNumber":"408-555-1212"
}

CURL

  <curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Jack\", \"lastName\": \"Smith\", \"email\":\"jacksmith@gmail.com\", \"phoneNumber\":\"408-555-2323\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/registerStudent "> 

###  * **Sample Output **
Rows Inserted: 
StudentId   Name                                                Email                       Phone Number
9           Jack Smith                                          new1@email.com              5085552222
20          Jack5 Smith                                         Tracy@Jermy.com             408-555-1212


##* **Method: Update Student**
  
  	POST 
  
	### *  **URL Params**

	<none>
   
	###* **Data Params**
Postman 
POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/updateStudent

Body raw JSON
{
	studentId":"[int]",
	“email":"[String format $#@$#.com]",
	"phoneNumber":"[String format ###-###-####]"
}
###* **Success Response:**
    * **Code:** 200 <br />
    Rows updated: updated student details 

###* **Error Response:**

  * **Code:** 404 not found <br />
    **Content:** `{ error: "Record Not Found" }`

###* **Sample Call:**
Postman 

POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/updateStudent

Body raw JSON
{
	"studentId":"991”,
	"email":"new1@email.com",
	"phoneNumber":"5085552222"
}

CURL

  <curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"991\", \"email\":\"jacksmith@gmail.com\", \"phoneNumber\":\"408-555-2323\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/updateStudent "> 

###  * **Sample Output **

  Rows updated: updated student details
StudentId   Name                                                Email                       Phone Number
9           Jack Smith                                          new1@email.com              5085552222 


##* **Method: Delete Student**
  
  	POST 
  
	### *  **URL Params**

	<none>
   
	###* **Data Params**
Postman 
POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/deleteStudent

Body raw JSON
{
	studentId":"[int]"
}
###* **Success Response:**
    * **Code:** 200 <br />
    Rows updated: updated student details 
StudentId   Name                                                Email                       Phone Number
9           Jack Smith                                          new1@email.com              5085552222 

###* **Error Response:**
  * **Code:** 404 not found <br />
    **Content:** `{ error: "Record Not Found" }`

###* **Sample Call:**
Postman 

POST http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/deleteStudent

Body raw JSON
{
	"studentId":"991"
}


CURL

  <curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"991\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/deleteStudent "> 

###  * **Sample Output **
Rows updated: Deleted student 
StudentId   Name                                                Email                       Phone Number
5           Pemmy Scott                                         Pemmy@scott.com             6505551232


## * **Enroll in class API

## * **Method: enrollInClass**
  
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

###  * **Sample Output **
	You are succesfully enrolled in the class

#* **Meeting API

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
  < curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"1\", \"subjectId\": \"1\", \"date\":\"05/03/2020\", \"time\":\"16:30\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/scheduleMeeting "

### * **Sample Output:**
Meeting scheduled : 05/03/2020 at  16:30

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

  < curl  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/getMeetingScheduleForStudent?studentId=1

### * **Sample Output:**
Meeting id   Student Id     Subject Id   	Date      		Time
7 	           1        	       1        	  03/23/2000   		4:00
11	           1    	       2      	  03/23/2000   		4:30
15 	           1     	       2            	 03/24/2000  		 5:30
20  	          1      	      2          	  04/29/2020		 6:30
21    	          1        	      2          	  05/29/2020		 6:30


## * **Method deleteMeeting
 
Post
  
### *  **URL Params**
“scheduleId”=[integer]
  
### * **Success Response:**
    * **Code:** 200 <br />
    ** `{ List of all the meetings for a student}`
 
### * **Error Response:**

	  * **Code:** 400 Bad request <br />
    	**Content:** ‘{Record not found’}
	    
### * **Sample Call:**
Postman

GET http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/deleteSchedule
Body raw JSON
{
	"scheduleId":"31"
}

CURL
  < curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"scheduleId\": \"31\""}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/deleteMeeting "

### * **Sample Output:**
“Meeting deleted Successfully”

