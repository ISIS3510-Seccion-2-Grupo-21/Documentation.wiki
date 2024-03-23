# Business Questions
For our Business Questions, according to what we discuss in class, we implemented some of them on our own without any third parties, and others we used support on third parties. In total, these sum up over the required ones, however the Firebase based ones are simpler to implement and these are mainly the Type 1. Therefore, we have the following Business Questions implementations.

## Type 1 (App's Telemetry):
Questions that are related to crashes, bugs, performance, stability issues, device-related statistics, etc.

* What is the most common cause of app crashes at peak hours?
* How many users download the application per month?

## Type 2 (Direct User Experience):
Questions that focus on improving user experience in the daily usage/interaction.

* Which users spend the most time on the app? Which users spend the least?
* Which are the most used functionalities in the last month?

## Type 3 (Feature Analysis):
Questions that help the business to decide about the implementation of a new feature, or removal/update of an existing one.

* Which core functionalities are not being used in the app in the last six months?
* Are there any emerging trends or user feedback indicating a demand for additional safety-related features beyond the current offerings?

## Type 4 (Benefits from Data):
Questions that help the business to understand how they can make profit or take advantage from its data with third party companies.

* How frequently are students utilizing the evacuation alerts feature during emergency situations, and what is the average response time for students to acknowledge these alerts?
* Are there opportunities to analyze the data to identify trends in emergency incidents and allocate resources more effectively?

## Type 5 (Mixed Business Questions):
Questions that are meant to answer more than one topic from the other four types.

* Is there a correlation between the OS of the user and app performance (e.g., crashes or slow loading times)?
> Type 1 as it is talking about the performance of the app Type 3 as we are relating the experience of the application based on the performance

* How retrieving data during a campus emergency can impact evacuation route optimization for users?
>Type 4 as it finds value on recollecting the data and making comparisons Type 2 as it measures the experience of the user while using the app

# Analytics pipeline

![Analytics pipeline](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%202/analytics.png)

**Data Source:**
Firebase services (Realtime Database, Cloud Firestore) are chosen as the data sources since they are the primary sources of data for the application.

**Ingestion and Integration Layer:**
AWS Glue is used in the ingestion and integration layer because it can handle batch data ingestion and transformation from Firebase into the data warehouse or storage layer.

**Storage layer:**
Amazon Redshift is chosen as the cloud data warehouse for storing structured data, while Amazon S3 is selected for storing raw or processed data as an object storage solution.

**Processing/Computation Layer:**
AWS Glue is used for cleaning, joining, and aggregating the data stored in Amazon Redshift or Amazon S3.

**Presentation Layer:**
Tableau is chosen as the visualization tool. This will collect the results from the processing layer and present them in a dashboard that will help answer business questions.


# Architectural Design

## Architectural Patterns

### Swift
For our iOS development, we have opted for the MVVM (Model View View-Model) architectural pattern. MVVM clearly separates the parts that are in charge of the business logic, MVVM is based on having a modular and scalable structure for our applications. In MVVM, the Model represents data and business logic, the View is responsible for the user interface and data presentation, and the ViewModel acts as a bridge between the View and the Model.

The ViewModel in MVVM allows you to manage the state of the application by responding to input events, such as user interactions or network responses, and adjusting the state of the user interface accordingly. This component is responsible for converting Model data into forms that the View can display and respond to View events, updating the Model as necessary.
![MVVM 1](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/assets/84109547/8c82d760-490b-46fc-be72-891bfa1bac1a)
![MVVM 2](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/assets/84109547/dbc551da-5ca1-44f1-aa85-719bedb9b1be)


### Flutter
For our Android development, we've opted for the BLoC architectural pattern. BLoC refers to a Business Logic Component, serving as a design pattern to segregate the presentation layer from the business logic layer. Bloc facilitates state management by responding to input events and adjusting the user interface accordingly. Events, representing input signals like user interactions or network responses, trigger state changes within the Bloc, which acts as an intermediary between the UI and the business logic. The current state of the application, be it loading, error, or success, is managed by the Bloc, while the UI layer, comprised of widgets, remains responsible for rendering based on the current state without directly handling business logic.

![Bloc 1](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%202/Bloc%201.png)

![Bloc 2](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%202/Bloc%202.png)
Swiftui class diagram 
![Diagram Classes](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%202/dise%C3%B1o%20de%20arquitetura%20swiftui.drawio.png)
Android class diagram
![Diagram Classes](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%202/BLoC.jpg)
In Flutter we implemented it by organizing the repository in 3 main components, the packages, that are the layer in charge of the data and the business logic. The Screens and the Blocs. The blocs are created by using the VScode extension Bloc.


## Design Patterns

In the context of BLoC (Business Logic Component) in Flutter, several design patterns are commonly used:

* Observer Pattern: BLoC leverages the observer pattern to notify the UI layer (widgets) of state changes. Widgets subscribe to the BLoC and are notified when the state changes, allowing them to update accordingly.

* Singleton Pattern: BLoC instances are often implemented as singletons to ensure there's only one instance of the BLoC throughout the application. This ensures that all parts of the application are working with the same state.

* Repository Pattern: The repository pattern is used alongside BLoC to abstract the data layer from the business logic layer. Repositories provide an interface for fetching and storing data, shielding the BLoC from the details of data retrieval and allowing for easier switching between different data sources.

* DAO (Data Access Object) Pattern: DAO pattern is often employed in conjunction with repositories to encapsulate the logic for accessing data from specific data sources, such as databases or network APIs.

In the Context of MVVM ( Model, View, View Model) in Swiftui, several design patterns are commonly used:

* Observer Pattern in MVVM:Views subscribe to the ViewModel using the Observer pattern. When the state changes in the ViewModel, the views are automatically notified, allowing them to update their UI accordingly.

* Singleton pattern in MVVM:ViewModels are often implemented as singletons, ensuring that only one ViewModel instance exists in the entire application. Communication with the Database is only done through the Firebase Manager class.


* Delegate pattern in MVVM:The Delegate pattern can be used to allow communication between the ViewModel and other parts of the application. For example, a view can act as a delegate to the ViewModel or some other view, allowing the ViewModel to notify the view about important events, such as the completion of an asynchronous task or the selection of an item in a list.

# Implemented features

Here are all the features that have been implemented for our application:

-	Authentication Feature: Users of the application are able to sign into the application with their very own credentials and keep all their user data within their account. This authentication process can be made both using a traditional ‘create an account’ method, or using an already created Microsoft account (preferably a institutional one).

-	Campus Map Feature: Within the application, users have the possibility to access the map of the university campus (currently available for Universidad de Los Andes exclusively) and in it, it is possible to identify the common meeting points that have been defined in case of an emergency or evacuation.

-	Chat Feature: Users of the app have access to a real time chat with student brigadiers in case of any kind of situation or emergency. The users can see who is the brigadier and how long it has been since they checked the chat to ensure a fast response. All the information disclosed via this chat is completely confidential and accessible by the user-brigadier parties only.

-	Analytics Feature: The application is connected to an analytics service that allows us to monitor the activity of the users in the application; particularly, information regarding interaction time, recurrent users, average user retention etc. With this information we can understand if the application is being used or not, and make the necessary improvements to guarantee a satisfactory user experience.

-	Crash Analytics Feature: This feature is focused in reporting all the malfunctions and errors that occur during the application’s operation and presenting this data in understandable visualizations so we, as developers, can understand the bugs that are happening and start working in possible solutions as soon as possible

# Ethics video
In the following video we have all reflected and talked about the personal ethical concerns, the professional ethical concerns, the environmental and social concerns of our product and the ethical implications of our product in the world and the people.

Link to the video:

[Ethics Component](https://uniandes-my.sharepoint.com/:v:/g/personal/s_latorre_uniandes_edu_co/ER75i0B_1ixKkyoQgPYZBsQBxx-Y1JzPwY5qjIMKXucE2w?e=KxsL9D)