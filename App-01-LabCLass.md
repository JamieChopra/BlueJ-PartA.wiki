## App01 LabClass
### Description
The LabClass class represents an enrolment list for one lab class. It stores the time, room and participants of the lab, as well as the instructor's name.  Code already exists for most of the features. but the code has not been tested.
### Requirements 1: Testing
* Test App01 the LabClass project by creating a new LabClass called co452Lab and enrolling three new Students (make up unique names).  This LabClass will be held on Tuesday 29th September 2020 in room G100 taken by instructor Nicholas Day.
* Also test that the students can be updated with 20 credits,  and that a student name could be updated to correct a spelling mistake for example. 
* Document your testing by selecting View ->  Show Terminal in BlueJ and then Select Options -> Record Method Calls.  When the testing is complete save to a txt file as LabClassTests.txt
### Requirements 2: New Features
* Create a new class called Course which contains a code number and a title, e.g. G400, Computing.
* Add a new field to the Student class for Course and a method to add a course to a student.
* Modify the Student.print() method so that it prints out the student’s course.
* Test that it works
## Design
![App01 Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App01-classes.jpg)
## Testing
*Requirement 1: https://github.com/JamieChopra/BlueJ-PartA/blob/master/app01-lab-classes/Testing%20App01.txt
*Requirement 2: https://github.com/JamieChopra/BlueJ-PartA/blob/master/app01-lab-classes/Testing%20App01%202.txt

## Evaluation
During this task I succeeded in creating a new lab class, enrolling three new students and implementing the date, room number and instructors information, I also succeeded in testing the students (objects) by invoking the methods that edit the credits and the students names.

I also succeeded in implementing a new class "Course" which then I created a link between this class and the "Student" class, the new class allows a user to add an object containing a code number and title, a new field was added to allow for a course to be added to a student, the student print method was then modified to print the course title and code number along with the previous information provided by the print method.*
