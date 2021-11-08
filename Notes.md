
### 19/10/2021 Github related

* Whenever users want to add description, they should avoid dialogues as well as using subjects and possessive pronouns.

* Messages should be short and as specific as possible.

* Language shouldn’t be conversational.

* Everything need to be documented in a descriptive way. Conversational language is only possible when users face a difficulty they can not solve or when they need another’s opinion.

* When to refer a task to someone it is better to help her/him by adding some useful links or references.

* When user wants to close an issue they better add some comment.

### 19/10/2021 Time currency project related

* A platform where people offer and get services from other community members.

* Economy is based on time.

* Everybody's' time means is as valuable as others.

* There should be variety of services, not only classic ones.

* A community where people can shine in their diversity.

* When user offer a service, she/he should mention what is the service, What is the duration of it and When is due time.

* In order to get service, users  need to have some time credit so when they login they should get some small credit as a sign up bonus.

* This community is about giving and receiving.

* Community should have a mechanism to show new comers too, as new comers obviously don’t have good reputation based on their rate and recommendation.

* Users shall be able to create events.

* New events should pop up to the timeline so that users can get informed as soon as entering into the platform. Its like a Facebook timeline where people can see who joined. 

* People should can make friends at those events

* When we want to make scenarios, we don’t just say a user we shall give that person a name, a degree and a place where they live and person's interests.

* If user is looking for a special service but there is not such a thing, user shall be able to mention it in a request part.

* For joining the events users don't get short in their credits. they should be free.

* Users should be able to follow and block each other.

* Amount of people joining a service shouldn’t be unlimited.

* There is only accept and decline process for getting attendees.Decline can be done through a message

* If service provider decided to make any change inside the system she/he should cancel the existing one and make a new one.

* When user wants to cancel the service either as giver or receiver it shall slightly affect reputation or credit.

* System shall know when a service is agreed upon so if people don’t show up it understands

* Think about what if a person givers service to 20 people would she gain 20 credits for 1 hours serve? Doesn’t seem fair

### 26/10/2021 Time currency project related

* Whenever we have a list of documentations, it is a better practice to add numbers to each part instead of bullets. As this way coworkers can refer to each document in a more specific way.

* In order to add numbers to each line, we only have to add 1.

* For requirements part do not add any technical requirements such as user interface.

* Requirements need to hold an act, for example instead of account should hold email.. you shall say: guests shall be able to create a profile by adding their email.

* It is better if we first start with the basic questions and requirements and build up our understanding based on on them.

* Try to group your requirements and questions Into related categories.

* Issues, when completed should point to where the work is. For example, "Requirements is done" is not helpful. Where are the requirements?

### 02/11/2021 Time currency project related

* Your application can be working on both mobile and Web, or only one.

* There will be a set of different requirements when you design for mobile or Web, as for example mobile is limited in charges, battery, attention of people who use mobile app is also limited, interaction is not that much easy on mobile app as well, so you should consider both of them in case of readability and interactivibility.

* The backend should provide an API

* Having an API experiences is part of syllabus

* We are gonna use Docker too

* We are going to use Django and Python or java and spring and for the database part mysql mongoDibi , poysisql but don’t use sql light

* Djangos default comes with sql light so be careful

* Backend is going to be packaged with Docker and deployed

* We are gonna have test cases too such as unit tests, version managements

* For the next week you should finish up your requirements

* You can use java script for the frontend

* Elastic search is not required but it is a good idea to use it

* You can use any technology that you think would improve the architecture

* You can host your application on amazon web services, azure is an option that Bogazici student can get credit and AWS has it for all students

* Never bring information about password and services for the first code

* We should do something about automatic update for different inputs —> so we need to do automative testing, automative population for example you can use faker library of python, or instead of doing interactive registration we can make scripts that populates so for sure test this part during the testing to see if all these functionalities are actually working, for example is my search functionality working and if its working is it able to list all the demanded service, all the testing in software engineering has the same pattern, which can be expected case and the actual case, so when we are testing first I need to set up my environment requirements so that I know what should happen when I click this button.

* Unit testing must be written while you are coding a function or class, and the good thing about them is that every time you are updating the system they automatically get executed

* What to do next week:

* Final version of requirements

* Sequence diagram for the system, such as design to create offers, finding offers, matching offers

* For doing so first thing is to pick the use case, by identifying the core functionality
* (Identify the use case that you prepare the sequence diagram for)

* Determine which objects are required for successfully execute these uses cases like a class diagram that represents the data that is required for my application

* So something like cost diagram, to say I need these classes, these data, these methods and it means that for example I believe these classes are validate for these applications, how can we be sure? Cause these classes need to satisfy the uses cases.

* So we need to determine the essential objects for our use cases, and put the on our sequence diagram on the top, then the data needs to flow between the objects, how is it possible? Via methods. This process starts by user, using a particular method to send the data

* So then we look at our diagram carefully and say, ok so user send the user id and title and description with these methods, the she creates offer with this methods and sends it tot he offer object,

* So when you look at your offer object you should see that oh the offer object shall have create offer method inside, with the user id, tile and description, then you should go on for the continuous scenarios, the what happens then what happens. For example sometimes we make the requests from the data base, so we need database.

* Then you have to think about the restrictions and errors that may happen, for example when you are creating an offer can anything goes wrong, for example if you had maxed your credits and you can not create an offer.

* You need to show these kinds of restrictions on the diagram to cause it is related to the core functionality.

* So wen need to think about these when I am designing not when we are in the middle of implementations.

* Bear in mind that everything depends on requirements so everything you add to the cost diagram shall be on the requirements as well.

* There is nothing so special

* So fo the next week,:
* Sequence diagram with only one use case and it uses the objects that you design on your class diagram + final requirements


