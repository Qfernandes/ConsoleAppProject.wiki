# Description
This is a Distance Converter where the user can convert their distance from and to miles, feet and metres

# UML Design
I designed an BMI activity diagram as shown below.
## UML Design
![distance converter uml](https://user-images.githubusercontent.com/114498791/222970799-313efa63-46aa-4d27-ac35-30a89624fddb.PNG)

# Screenshots of the Distance Converter
## Application choices
![program choice capture](https://user-images.githubusercontent.com/114498791/222971637-a178b034-9bae-4bf2-bf88-f1f4f37efe96.PNG)

## Miles To Feet
![test1](https://user-images.githubusercontent.com/114498791/222971239-8fb7850f-25f9-4a1d-8da0-469e2adf5c54.PNG)

## Feet To Miles
![test2](https://user-images.githubusercontent.com/114498791/222971277-610f9bbc-b5a3-48a2-ace4-2d75df90ecfe.PNG)

## Miles To Metres
![test3](https://user-images.githubusercontent.com/114498791/222971312-cc844264-baf4-4854-a9e4-8c7b316eca39.PNG)

## Metres To Miles
![meterstomiles](https://user-images.githubusercontent.com/114498791/222972871-91e7b783-8e90-45df-bd44-a2e5534804d8.PNG)

## Feet To Metres
![test5](https://user-images.githubusercontent.com/114498791/222971407-6da07d00-34c9-44fd-abcd-ca52d330aca6.PNG)

## Metres To Feet
![test6](https://user-images.githubusercontent.com/114498791/222971455-0d943f49-959e-49e2-a42b-54eacbf06d29.PNG)

## Invalid Choice
![test7](https://user-images.githubusercontent.com/114498791/222971519-1b187d8d-a1bf-4022-9e92-ec16e4517a7a.PNG)

## Invalid Distance
![errordistance](https://user-images.githubusercontent.com/114498791/222972440-66e61312-ba83-42c1-a29f-ba78f162b8d3.PNG)

# Testing
## Black Box Testing
| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Application Choices  | 1  | Distance Converter App should run  |  Distance Converter App runs |
|  1 | Application Choices  | 2  | BMI App should run  |  BMI App runs |
|  2 | Miles To Feet  | 20  |  feet= 105600 |  20|  miles= 20|
| 3  | Feet To Miles  | 10|  feet= 105600  |  20|  miles= 20|
| 4  |  Miles To Metres  | 20  |  miles = 20 |  105600  |  feet = 105600  |
| 5  |  Metres To Miles  | 20  |  miles = 20 |  105600  |  feet = 105600  |
| 6  |  Feet To Metres  | 20  |  miles = 20 |  105600  |  feet = 105600  |
| 7  | Metres To Feet  | 20  |  miles = 20 |  105600  |  feet = 105600  |


## Invalid Black Box Testing
# Testing
## Black Box Testing

| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Invalid Choice  | 5  | output error message  |  error message is displayed |
|  1 | Invalid Distance  | 1q  | output error message  |  error message is displayed |


# Evaluation
Overall I believe I done very well in my app 1- distance converter as I fulfilled the requirements, I can use 6 conversions to convert from and two miles, feet and metres. I've used choices so users can select which unit they can convert from and to distance. I've generalised the Conversion Methods so there is no duplication of code. Moreover, all my calculations work even though I faced a lot of issues. I faced a lot of issues especially indentation, syntax and code when generalising the method, but eventually I overcame these issues and my app is functional.

Improvement I can make is to add a quit to stop the program
Second Improvement I could do next time is to add a confirmation message
Third improvement is to add a web user interface
Fourth Improvement is to use unit testing
I recommend to add a class diagram on visual studio code