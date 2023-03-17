# Description
This Student Grades App allow a tutor to input, calculate and output 10 student marks. It can convert the marks to grade. 
It can find the mean, minimum and maximum based on the students marks.

# UML Design
I designed an Student Grades Activity Diagram as shown below.
## Activity Diagram
![Student Grade activity diagram](https://user-images.githubusercontent.com/114498791/225773379-7673d073-b55a-4d31-9fd5-a53a8d7a3c10.PNG)


## Class Diagram
I designed an Class Diagram as shown below.
![class diagram](https://user-images.githubusercontent.com/114498791/225916516-7947e912-d814-4d07-88f1-90f218284745.PNG)

# Screenshots of the Student Grades App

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
|  1 | Application choice  | 3  | Student Grades should run  |  Student Grades runs |
|  2 | Program Choice  | 1 = Input Student Marks   2 = Output Student Marks  3 = Output Statistics  4 = Grade Profile  |  All 4 choices should run  |   Runs efficiently|
|  3 | Input Student Marks  | 22 |  Should accept 22 as integer | Mark accepted |
|  4 | Output Student Name & Marks  | Donna = 34  | Should output each student Name and their Marks| Outputs Student names and marks |
|  5 | Calculate Stats - Mean  | Mean = Total/ StudLength (90+54+12+65+22+22+20+23+20+22)/10 = 35   |  Mean = 35 | 35 |
|  6 | Calculate Stats - Minimum & Maximum  | Marks= 90,54,12, 65,22,22,20,23,20,22  |  Min=12  Max = 90 | Min=12  Max = 90 |
|  7 | Grade Profile- output percentage | Marks= 90,54,12, 65,22,22,20,23,20,22 == 1 count 10% | 1 count 10% | Outputs it correctly |


## Invalid Black Box Testing

| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Invalid Choice  | 5  | output error message  |  error message is displayed |
|  2 | Invalid Student Mark  | y  | output error message  |  error message is displayed |

# Evaluation
In my opinion, I achieved completing the Student App Grade because I was able to fulfill the requirements, as my app can able to input, output marks for all students, Calculate and output the mean, minimum and maximum. 

Also, can output the grade profile of how many students have the same grades with percentage. 

During the implementation of the app, I encountered issues. 
I encountered issuse of calculating the Mean as it couldn't count how many students listed, then I used "length" which eventually worked. 

I also encountered issues, I missed out on adding semi colons at the end of the code line. 

I also had problems of running the code as I had similar variables name  which made my code hard to read, so I had to rename my variables  e.g. Minimum to MinimumSM.

Throughout this app project, I gained a lot of knowledge as well as skills such as problem solving, as I encountered many issues that I eventually overcame. Gained a lot of self confidence, was able to code in my independent and dealing with some issues. 

Even better if is to make a table for listing all the students with their marks.
Add a quit choice so users can quit the app.
Add a web page for my app.
Add a Pie chart.
Do Unit Testing.

In conclusion,  I believe I done well and would aim to take these improvements for App 4.