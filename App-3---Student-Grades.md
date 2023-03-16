# Description
This Student Grades App allow a tutor to input, calculate and output 10 student marks. It can convert the marks to grade. 
It can find the mean, minimum and maximum based on the students marks.

# UML Design
I designed an Student Grades activity diagram as shown below.
## Activity Diagram

## Class Diagram

# Screenshots of the Student Grades App
## Application Choice & Program Choice

## Input Student Marks
User can input marks for all 10 students including Nick, Sam, Desmond, Kate, Holly, Donna, Frohu, Sha, Melria, Tika.


## Output Student Marks & Grade
User can output marks for all 10 students

## Mean, Minimum, Maximum
Based on the marks inputted for all 10 students, it will calculate the mean, minimum and maximum.

## Grade Profile
Displays the grade for all 10 students.

## Invalid Choice


## Invalid Output


# Testing
## Black Box Testing
| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Unit Choice  | 1  | Imperial Unit should run  |  Imperial Unit runs |
|  2 | Unit Choice  | 2  | Metric Unit should run  |  Metric Unit runs |
|  3 | Imperial Unit- Enter weight in pounds and stones  | Stones = 15 Pounds = 5         (Stones * 14) + Pound = 215 pounds |  pounds = 215 | 215 |
|  4 | Imperial Unit- Enter height in feet and inches  | Feet = 3 Inches 1                (Feet * 12) + Inches = 37 inches |  inches= 37| 37|
|  5 | Imperial Unit- BMI  | Pounds = 215 Inches = 37 |  BMI = 110.40 | 110.40 |
|  6 | Metric Unit- Enter weight in kilograms  | Kilogram=90 |  Kilogram=90 | 90 |
|  7 | Metric Unit- Enter height in metres| metres = 2 |  metres = 2 | 2 |
|  8 | Metric Unit- BMI  | Weight= 90 Height= 2|  BMI = 22.5 | 22.5 |


## Invalid Black Box Testing

| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Invalid Choice  | 5  | output error message  |  error message is displayed |
|  2 | Invalid Distance  | 1d  | output error message  |  error message is displayed |

# Evaluation
Overall, I believe I done well in my app 2 as well because since I gained knowledge from my first app, I was able to use that knowledge for this app, I feel I had more confidence of doing this app and didn't get much error such as indentation error and syntax error. I fulfilled the requirements as I created a choice for the user to select either imperial unit or metric unit, and I can ask the user to enter their  weight and height in both imperial and metric units. What I especially done well is for the Imperial Unit, I converted the stones into pounds for weight and converted the feet into inches, so it could calculate their BMI. Based on their BMI, it will indicate their BMI. Both units can output the BAME message to inform the user.

First Improvement to add a unit testing, also a quit to stop the program e.g. choice 3 would be to quit the program. Add a confirmation message would be my next improvement. Also, to add a web user interface. 