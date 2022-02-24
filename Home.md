# About application

1. [What is BabyCareGuide?](#What-is-BabyCareGuide?)
2. [The solution architecture of the app](#The-solution-architecture-of-the-app)
3. [Technology stack](#Technology-stack)
4. [Considerations for extendibility](#Considerations-for-extendibility)

## What is BabyCareGuide?

Keeping track about a babies' growth is a essential thing to do have a healthy grown baby and also, maintaining the vaccination process according to a given standard schedule will help to improve the immunity system of the baby. BabyCareGuide is application which is created to track and manage the development of babies from 0 to 5 Years. 
This application is extremely helpful to care about your baby, in order to keep track of the baby's daily progress and this app provides a well managed vaccination schedule for your baby.<br>

_BabyCareGuide can be used to,_

* View details about the baby
* Check the BMI value of the baby
* View the vaccination schedule
* Get notifications in vaccination days<br>

      

## The solution architecture of the app


> ### **_High-level system organization_**

<p align="center"><img width=25% src="https://user-images.githubusercontent.com/97469588/155584439-84d1330e-008a-483e-b2ae-267c9bb79478.png"></p>

By using an architecture, we can increase the stability of the application and make it easier in testing. Also, it will set boundaries between components in the system, which would decide the components usage. Here, there are 3 layers, presentation layer, logical layer and storage layer.<br><br>
Activities and all other components in the app are displayed in the presentation layer and data displayed in this UI layer will be changed when the user edit the details or when updates happen.<br><br>
Logical layer contains all the logics that are required to execute the activities in the application. For example, registering a baby in the system when register button is clicked, navigating through the application when relevant buttons are clicked, sending notifications etc.<br><br>
Storage layer consist of logics which are required to access data from the storage when relevant activities need them.<br><br>




> ### **_Flow of data through the system_**

When user enters details of baby using registration form, they go into a local database.
By using that database, calculations and processes were done by according to required outputs.

<p align="center"><img width=55% src="https://user-images.githubusercontent.com/73567971/155488282-0232de02-bd32-47bb-8112-21f5b0eebc58.png"></p>


> ### **_Flow of control through the system_**

<p align="center"><img width=45% src="https://user-images.githubusercontent.com/73567971/155489279-ccea8a5d-1dcb-45c9-8d8c-d88c3cc650ea.png"></p>

> ### **_Features of the application_**

<p align="center"><img width=25% src="https://user-images.githubusercontent.com/97469588/154854020-f65b3f43-b470-4c5d-88e5-e1bc56c1e78f.jpg"></p>


By using the buttons in the home activity of the application the users can navigate through the actions which are available in the system.
	
The details entered through the register form will be displayed in the Details section and the last updated values of height and weight also will be displayed there.

_**Name Panel**_<br> By using the bottom sheet which will be prompt by using the name panel, the user can select the relevant babies’ name to use the app customized to that baby. Also, a user can register a new baby to the system or remove an account of a baby in the system.

<p align="center"><img width=20% src="https://user-images.githubusercontent.com/73567971/155490294-f3cf9d09-db28-49db-b005-c701567a4f02.png"></p>


_**Details**_ <br> By using the details option the user can view the details of a baby who is already in the system and edit the account details.

<p align="center"><img width=20% src="https://user-images.githubusercontent.com/73442097/155600350-2900f1d5-b8ed-491e-ae1d-fae5f8c34845.png"></p>

_**Vaccination**_<br> The vaccination option in the application will help the user to view the details about the standard vaccination process and also the user will get relevant notifications about the upcoming vaccination process.

<p align="center"><img width=20% src="https://user-images.githubusercontent.com/73442097/155600394-19f37747-224a-424a-ac93-a292ceae1198.png"></p>



_**BMI**_<br> In the BMI option the user will be able calculate the BMI value of their child according to the current height and weight values entered. Also, the system will indicate the weight status category of the child according to the calculated BMI value.

<p align="center"><img width=20% src="https://user-images.githubusercontent.com/73442097/155599356-7e768d23-28be-405d-90ff-b9a44e35793d.png"></p>



_**Settings**_<br> Setting section can be used to edit notification options in the application. Also used to set reminders for notifications.<br>

<p align="center"><img width=20% src="https://user-images.githubusercontent.com/73442097/155599422-437b0e78-7709-4c26-b98e-9c0facd51ed6.png"></p>

> ### **_Storage of data_**

SQLite is the database system which is used to store all the information associated with the application and therefore, the database is a locally managed database.<br> 

In the database, different tables will be used to store the data about Babies, parents, babies’ vaccination process, Standard weight, height and vaccination details. Since there can be many babies in one application, different id s will be used to identify a baby.<br><br>



## Technology stack

Android studio : Integrated development environment(IDE) for Android app development<br>
Java           : Language used<br>
XML            : Used to create the UI<br>
SQLite         : DBMS used<br>
Room           : Provides an abstraction layer over SQLite<br>


## Considerations for extendibility

* Adding graphs which includes babies growth details
* Send notifications as emails
* Include details about babies responses over the time
* Include details about the doctors and healthcare centers
* Provide the emergency calling 
