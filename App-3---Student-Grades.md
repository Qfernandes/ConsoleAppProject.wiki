# Description
This Student Grades App allow a tutor to input, calculate and output 10 student marks. It can convert the marks to grade. 
It can find the mean, minimum and maximum based on the students marks.

# UML Design
I designed an Student Grades activity diagram as shown below.
## Activity Diagram
![Student Grade activity diagram](https://user-images.githubusercontent.com/114498791/225773379-7673d073-b55a-4d31-9fd5-a53a8d7a3c10.PNG)


## Class Diagram
![class diagram](https://user-images.githubusercontent.com/114498791/225773430-ccab722f-7b7b-4804-879e-f700b64a9b72.PNG)

# Screenshots of the Student Grades App
## Application Choice & Program Choice

## Input Student Marks
User can input marks for all 10 students including Nick, Sam, Desmond, Kate, Holly, Donna, Frohu, Sha, Melria, Tika.
![input student mark test 1](https://user-images.githubusercontent.com/114498791/225772030-400883fa-48c9-44fd-95fb-2ae556b3b095.PNG)


## Output Student Marks & Grade
User can output marks for all 10 students
![test 2 output student marks](https://user-images.githubusercontent.com/114498791/225772314-72c49a5c-2329-4981-b501-bcd404f437c2.PNG)
![test 3 total number of students](https://user-images.githubusercontent.com/114498791/225772343-4da46fe0-bbcb-4f62-a315-542e98bb3fd0.PNG)

## Mean, Minimum, Maximum

Based on the marks inputted for all 10 students, it will calculate the mean, minimum and maximum
![test 4 student mean minimum and maximum](https://user-images.githubusercontent.com/114498791/225772367-75e997ac-582c-4861-a30a-cb568fd22207.PNG)

## Grade Profile
Displays the grade for all 10 students.
![test 5 Grade Profile Output](https://user-images.githubusercontent.com/114498791/225772391-7cad1dc9-4856-43a3-9549-6d2cb8b9847e.PNG)

## Invalid Choice
![Student Grade invalid choice](https://user-images.githubusercontent.com/114498791/225772429-00e45fed-18bf-45f8-b401-4a825cd4b0c7.PNG)


## Invalid Output
![Student Grade invalid output](https://user-images.githubusercontent.com/114498791/225772415-3a457dc9-07a9-4229-aea0-861cf26ff6f9.PNG)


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