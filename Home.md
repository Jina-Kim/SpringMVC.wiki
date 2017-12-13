# Spring MVC
_Bachelor Management System_
1. You can get course details (sorted by course type or semester)
2. You can apply the course
3. You can look up the courses you've been applied

## Model
__Hibernate Validator__ included to validate the form data<br>
__Lombok__ included to reduce source amount<br>
The classes below is used to pass objects from the controller to the view
* Course
* CreditsBySemester
* CreditsByType

## View
__JSTL__ included to approach values<br>
__Bootstrap__ included for the responsive web design
* login.jsp
* home.jsp
* creditsemester.jsp - table of total credits by semester
* courses.jsp - table of courses by semester
* credittype.jsp - table of total credits by course type
* applycourse.jsp - form to apply course in 2018 1st semester
* currentcourse.jsp - table of 2018 1st semester courses
* courseapplied.jsp - view appears when the course is applied successful

## Controller
* LoginController - to customize login form Spring Security created
* HomeController - passes home.jsp view
* CourseController - binds request parameters to method parameters and call service

## Service
Access Database indirectly through DAO
* CourseService

## DAO
Access Database
* CourseDAO

## Filter
Intercepts the request and responses for security <br>
Not to accept people not authenticated
* CourseFilter
