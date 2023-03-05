# Description
This is a BMI Calculator, where it can allow the user to calculate their BMI based on their height and weight.

# UML Design
I designed an BMI activity diagram as shown below.
## Activity Diagram
![bmi uml](https://user-images.githubusercontent.com/114498791/222976027-6a609d77-bf69-4d1a-b2e4-356d0c25fec4.PNG)

# Screenshots of the BMI Calculator
## Unit Choice
![unit choice](https://user-images.githubusercontent.com/114498791/222976927-fb3e0094-be0b-46cd-969a-ede42864bfb6.PNG)

## Imperial Unit 
User can enter weight in stones and pound, height in feet and inches and calculates the BMI and outputs the BAME message
![imperial test](https://user-images.githubusercontent.com/114498791/222976897-235a13b2-3667-498b-b5cd-8fc45417f420.PNG)

## Metric Unit
User can enter weight in kilograms, height in metres and calculates the BMI and outputs the BAME message
![metric test1](https://user-images.githubusercontent.com/114498791/222976180-66f6b4b2-a0a2-4226-8241-83a30b1302b6.PNG)

## Invalid Choice
![metrictest error](https://user-images.githubusercontent.com/114498791/222976189-f357f040-c48d-469d-8a65-953e5348fdf1.PNG)

## Invalid Output
![image](https://user-images.githubusercontent.com/114498791/222976561-b0ee29ba-e2c6-4077-a32e-b2679ac3ce62.png)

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