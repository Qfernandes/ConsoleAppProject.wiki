# Description
This Social Network App will allow users to post pictures with a caption and  post messages. Also, has the option to display all added posts with their details.

# UML Design
I designed a Social Network Case Diagram and Class Diagram as shown below.
## Case Diagram
<img width="495" alt="case diagram social media" src="https://user-images.githubusercontent.com/114498791/228843504-beb0a893-f13c-4373-a7eb-5dadeca83ce2.PNG">


## Class Diagram
I designed a Class Diagram as shown below.
![class diagram](https://user-images.githubusercontent.com/114498791/225916516-7947e912-d814-4d07-88f1-90f218284745.PNG)

# Screenshots of the Social Network App

## Add a Message Post to the list of posts
![messagepost](https://user-images.githubusercontent.com/114498791/229030760-f7b55dc8-2c61-46cc-9a5f-f23d7d06cca8.PNG)

## Add a Photo Post to the list of posts
![postimage](https://user-images.githubusercontent.com/114498791/229030790-7a6d99c8-8e6f-4f94-b135-29a0827afe62.PNG)

## Display All Posts
![display1](https://user-images.githubusercontent.com/114498791/229030731-a5136732-e5e9-49ba-84af-7b9fa6caf10c.PNG)
![display2](https://user-images.githubusercontent.com/114498791/229030690-d1778d2c-a076-4558-9423-760f5c5927d8.PNG)

## Inheritance for all Posts


# Testing
## Black Box Testing
| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Application choice  | 4  | Social Network should run  |  Social Network runs |
|  2 | Program Choice  | 1 = Post Images   2 = Message Post  3 = Display All    |  All choices should run  |   Runs efficiently|
|  3 | Post Images  | name: josephine, caption: hello, filename: jpg   |  Should ask the user to enter their name, caption and filename, and should output details | Accepted |
|  4 | Post Message  | Message = I love travelling  | Should ask the user to enter their message, and should output details.| Accepted |
|  5 | Display All Posts  | N\A   |  Should display all posts | Accepted |

# Evaluation
I believe I done well in this app, as I did achieve to fulfil some requirements, as my app can able to post photos, post messages and display all posts. I also refactored the app by creating a Post class and inherited the classes which was easy to communicate between classes and remove duplicated code.
However, I found the App a bit challenging because inheriting was difficult in transferring in its certain place. I encountered many referencing errors such as missing the 'this' and missing the console referencing - consoleapp4. However I overcame these problems.
I wasn't able to remove because I encountered issues of the post id, that meant it couldn't locate the post id I wanted to remove. But this is the factor I would want to improve in my future projects.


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