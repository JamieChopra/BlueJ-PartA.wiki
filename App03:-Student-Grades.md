# App03: Student Grades
## Description
The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.
In this first version of the App you can assume that their will only ever be four modules, and no final grade can calculated unless the student has completed four modules.  Each module completed gains the student 15 credits towards completing their course.
You can use an ArrayList to store 4 modules if you understand that concept, or you can simple have four attributes in a Course, one for each of the modules.
## Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and a percentage mark.
5. A percentage mark can be awarded to a module
5. A course must contain four modules.
6. Module details can be printed.
7. Four modules can be added to a course.
8. The details of the course and its modules can be printed
9. A final grade can be calculated for a course consisting of 4 modules.
10. The final grade and the marks for the modules can be printed out for a student

Marks are always whole numbers and they can be converted into grades using the following conversion table:-
* Marks 0 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A
## Design
![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App03-classes.jpg)
## Testing
https://github.com/JamieChopra/BlueJ-PartA/blob/master/app03-studentGrades/Testing%20App03
## Evaluation
In this App I was able to complete all requirements, starting with Requirement 1, a student object can be made consisting of the Strings students name and id, for Requirement 2, a course object can also be created including the Strings title and a code number that are then input. The student can then be enrolled on a course via the method enrolOnCourse() this links the student to the course and therefore completes Requirement 3.

A module can then be created including a title and a module code that is input. By using the award mark method a percentage mark can be awarded to a module, four modules can be added to a course by using the addModule() method in the course class. Once four modules are added to a course the details of the course and its modules can be printed using the printModules() method in the course class. A final mark between the four modules is then calculated in the course class via the calculateFinalMark() method, which is then converted into a grade and can then be printed by also using the printModules() method, along with the final credit count for the course.

Overall I was successful in completing App03 as I covered all of the requirements and also demonstrated my knowledge of if statements, calculations within java, print methods for printing the results of calculations and using boolean true or false statements to show whether the student has passed or failed a module and also creating an enumeration to hold the grades X, F, D, C, B, A.