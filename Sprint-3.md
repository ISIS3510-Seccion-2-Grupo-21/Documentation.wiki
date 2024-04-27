# Implemented Business Questions
Implemented 6 business questions (BQ). These questions are different from the BQs from the Sprint 2
* **Type 4:** What are the most recurrent emergencies reported by the users in the last month?

![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Word%20Cloud.png)

* **Type 2:** How many brigadiers are available on the app to respond to emergencies reported via chat?

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/BQ%20type%202%20evidence.png" width="250"/> 

* **Type 2:** Does the user receive any feedback from the application indicating whether the application is online or offline?
<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Chat%20Online.png" width="200" height="400"/> 
<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Chat%20Offline.png" width="200" height="400"/>
 
* **Type 2:** What is the average number of active university brigade members using the application at different hours of the day?

![imagen](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/assets/84109547/476522ad-854f-4225-88d3-6d50bc4d4cf7)

* **Type 3:** How frequently are students utilizing the chat feature to communicate with the student brigade on a daily basis?
<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/image.png"/>

# List of implemented Functionalities
* OnBoarding Screens
* Sing up
* Log In
* Register
* Select Role
* Select Profile Picture
* Log In with Microsoft Account
* Log Out
* Map Location
* Chat Implementation
* Chat history
* Sending images through chat from gallery or camera 
* Chat with AI
* Enable and disable alerts
* Shake for panic


# Eventual Connectivity Solutions

Our Connectivity Solutions are based on constantly communicating to the user about their connection. That way, the anti-patterns are avoided, as the user knows the state every time.
## Flutter
We implemented an eventual connectivity strategy using the `connectivity_plus` package to monitor and respond to changes in the device's network status. Upon initialization, the app immediately checks for internet connectivity and dynamically updates its UI based on the `_isConnected` state, which is updated in response to connectivity changes. If no internet connection is detected, a message indicating the absence of internet is displayed; otherwise, the app proceeds to the LoginProcess screen, assuming internet connectivity. Firebase services are initialized at the application's entry point `(main() method)`, preparing the app to interact with Firebase services like authentication. The resulting screen when there is not connection is the following.

<div style="text-align: center;">
    <img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/No%20Connection%20Screen.png" alt="Eventual Connectivity Screen" width="200" />
</div>

This is the class implementation in dart. This is located into the `main.dart` file.

<div style="text-align: center;">
    <img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Checking%20for%20internet%20clas.png" alt="Eventual Connectivity code" width="770" />
</div>


## Swift
In order to guarantee an optimal user experience, we have defined several sets of strategies to handle situations where the internet connection in the user’s device is lost:
* We have restricted the use of features that obligatorily need to connect to the server to only usable when the device is connected to internet. This to ensure that in case the user has no internet and tries to make use of one of the internet-only features, the app does not fulfill the petition and avoids malfunctions or crashes.
* We have created an asynchronous task that constantly checks the quality of the internet connection and informs the user with messages in multiple views whenever their connection is lost or unable to complete the requirements. This guarantees that the user always knows when they have internet, and thus know which features are not available in this state.
* We have saved in the device’s temporal storage some important information of the app (information that is originally found in the servers). This way, the recent data will be saved in the device whenever a petition is successfully answered, and in case the internet connection is lost, the application can check for information available in the cache to ensure that, even if the data is not real-time, the user can make use of some of the features and views.


# Implemented Local Storage Strategies
## Flutter
We used the `shared_preferences` package is utilized to store and retrieve user credentials, specifically the email and password, locally. This allows the application to save user inputs securely on the device, enabling features like automatic sign-in or credential storage prompts. The `_loadSharedPreferences` function stores the email and password when the user chooses to save their credentials, while `_setSharePreferences` retrieves and populates the relevant fields if stored credentials are found.

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Shared%20preferences%20used%20when%20login.png" alt="Shared Preferences Usage" width="770">

## Swift
We have decided to store the user profile information in local storage. This is because each new application launch requires this data, which persists over time. It is particularly crucial as logging in is necessary for using other features of the application. Therefore, it is ideal to have this data stored locally to mitigate cases where the application needs to be used offline. Additionally, the application is intended for only one user per device. Profile information will be saved privately, while the profile picture will be saved publicly in the device's library.

# Implemented Multi-Threading Strategies
## Flutter
In Flutter, multithreading is managed using Futures to handle asynchronous tasks efficiently without blocking the main UI thread. Since Flutter operates with a single-threaded UI model, executing time-consuming operations directly on the UI thread can lead to unresponsiveness. Futures in Dart represent asynchronous computations, allowing developers to initiate tasks like network requests or file I/O operations without stalling the UI. Dart's concurrency model uses isolates for parallel execution, where each isolate has its own memory heap, avoiding the complexities of shared memory multithreading. In the project we have multiple Future calls and implementations. However, the most used one is for the register, login and logout repository where we manage the connections

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Futures%20in%20flutter.png" alt="Futures user_repo" width="770">

The code above is the interface for all of the functions in the `firebase_user_repo.dart` this is a repository that manages the connection to firebase for the user register, login and upload necesities. The code below is the Future implementation for the `SignIn` method.

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Future%20Examplo.png" alt="Sign in future" width="770">

## Swift
We implement the network monitor in the application, allowing it to detect real-time changes in the device's network connection. The NetworkMonitor class utilizes iOS's Network Framework to monitor the connection. When the connection state changes, the isConnected variable is updated, which can be observed by the application's views. A crucial aspect of this implementation is the use of multithreading, processing occurs on a background thread to avoid blocking the main thread, thus keeping the user interface responsive while monitoring the network.


# Implemented Caching Strategies
## Flutter
In our flutter application, the caching strategies are quite interesting. In the image below we can see the implementation of the profile photo for a user, that is shown before sent to a bucket in firebase Storage.

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/caching.png" alt="Caching" width="770"/>
 
While this doesn't involve traditional caching mechanisms like storing images in a dedicated cache manager, it does exhibit a form of state caching within the widget's local state `(_image)`. This technique efficiently manages the selected image data within the widget's scope, ensuring that changes are reflected promptly in the UI without the need for additional external caching mechanisms.

## Swift
Regarding the caching strategies, we have implemented two functionalities focused in enhancing the user experience and maintaining the application's usability during non optimal contexts. In first place, we have implemented the function to save the login credentials temporarly in the device (at the choice of the user), ensuring that the login process is fast and less tedious compared to having to manually input the credentials. The second feature is focused in maintaining the 'News' feature functional even when the internet connection is down. This is accomplished by saving in cache the most recent snapshot that has been succesfully retrieved from the server; this way, the user will always be able to see some recent news, even if they are not the real time data. Naturally, once the internet connection is reestablished, the application will bring those news to keep the user as updated as possible.
# Repositories
**Flutter:**
* [Flutter Repository](https://github.com/ISIS3510-Seccion-2-Grupo-21/resq-flutter)
* [Flutter Backlog](https://github.com/orgs/ISIS3510-Seccion-2-Grupo-21/projects/7)

**Swift:**
* [Swift Repository](https://github.com/ISIS3510-Seccion-2-Grupo-21/ResQ-Swift)
* [Swift Backlog](https://github.com/orgs/ISIS3510-Seccion-2-Grupo-21/projects/9)

# Ethics Component
[Ethics Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_latorre_uniandes_edu_co/EcO3U8bSTbNGnDyrDfKpYnIBLbaqdVIV73p-ZJR9LaNtSw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=N95nfB)

