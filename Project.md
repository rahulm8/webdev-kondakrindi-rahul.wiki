* ## Problem Statement

Research has shown that people tend to stick with their plans when they have written them down. Logging your work is a certain way to accomplish your goals. The single page application LogDown follows this line of thinking. It allows the users to log the food items that they have consumed every day. Logging the food consumption allows the users to monitor their daily calorie consumption.

## Application Description

The LogDown Application is designed to cater to two types of users 
* Client  
* Trainer

In addition to these two users, there is an anonymous user and an admin who has all the CRUD privileges.

The homepage of the application contains health, nutrition and fitness articles. This is also the view for an anonymous user. On the homepage, there is an option to either Login or Register. A user of this application can register either as a client or trainer. An option for making the selection is provided when a new user registers.

**Client**: A client user who has logged in will have the following features
* The client can log in the food consumed in a day. He will be provided with subcategories like Breakfast, Lunch, Snacks, and Dinner. He can search for a particular food item and a list of matching food items with their caloric information is provided. The client then selects the respective food item and logs it into his diary. If the client cannot find a particular food item that he was looking for, a provision will be provided for him to add a custom food item whose caloric content he should know. The caloric content of a food item is provided by hitting the "MyFitnessPal API" or "Nutrionix API". 
* The client also has a workout schedule which has been provided to him by the trainer. The client can follow this workout to accomplish his fitness goals.
    After the client has done logging his food intake for the day and performed the suggested workout, he has to click the "Submit Daily Log" button. The daily food log of the client is stored and can be viewed via a calendar.

**Trainer**: A user who has logged in as a trainer will have the following features
* A list of his/her clients is displayed when the trainer logs into his/her account. The trainer can select a particular client and provide the services.
* For a particular client, the trainer can provide feedback on his/her respective food log.
* The trainer can also generate a workout schedule for his client. This is done by tapping into the exercise database provided by "wger workout manager API" or "MyFitnessPal API". A trainer can generate a schedule for the following day only when the client submits his current day food log.

## Potential Domain Objects
* Food Log
* Workout Schedule
* Client List
* Feedback

## Potential Human Users
* Client
* Trainer
* Admin
* Anonymous user

## Goals the Client could accomplish using LogDown
* The client can keep an account of his calorie intake by maintaining a daily log and stay on track.
* He receives valuable workout schedules and other fitness tips from his trainer.
* By knowing the calorie content in various food items, the client can make wise food choices and avoid junk food.

## Goals the Trainer could accomplish using LogDown
* The trainer can earn money without his actual physical presence.
* Help clients live a more healthy and balanced life.

## Goals the Anonymous user could accomplish using LogDown
* Keeping informed with the latest health and fitness trends.
* Obtain the motivation to lead a healthier life by exercising and eating nutritious food.

## Relations between the different users
* A Client can be trained by only one Trainer.(many --> one)
* A Client can message his/her Trainer.
* A Trainer can train many Clients.(one --> many)
* A Trainer can message many clients

## Relations among the different users and domain objects
* A client can have a single food log for a particular day.(one --> one)
* A Client can have a single workout schedule for a particular day.(one --> one)
* A Client can have a single feedback given by the trainer.(one --> one)
* A Trainer can have a Client List. 
* A Trainer can provide feedback to many Clients.(one --> many)

## Relations among the domain objects
* There can be only one feedback for a food log.(one --> one)
* For one client list, there can be many feedbacks.(one --> many)
* For one client list, there can be many workout schedules.(one --> many)

## The UML Diagram for LogDown Application
(file:///home/rahul/Downloads/LogDown%20UML.pdf)
[UML Diagram]([I'm an inline-style link](https://www.google.com))
