# Implemented Business Questions
Implemented 6 business questions (BQ). These questions are different from the BQs from the Sprint 2
* Type 4: What are the most recurrent emergencies reported by the users in the last month?
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Word%20Cloud.png)
* Type 2: How many brigadiers are available on the app to respond to emergencies reported via chat?
<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/BQ%20type%202%20evidence.png" width="300"/> 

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

# Implemented Local Storage Strategies

## Flutter
We used the `shared_preferences` package is utilized to store and retrieve user credentials, specifically the email and password, locally. This allows the application to save user inputs securely on the device, enabling features like automatic sign-in or credential storage prompts. The `_loadSharedPreferences` function stores the email and password when the user chooses to save their credentials, while `_setSharePreferences` retrieves and populates the relevant fields if stored credentials are found.

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Shared%20preferences%20used%20when%20login.png" alt="Shared Preferences Usage" width="770">

## Swift

# Implemented Multi-Threading Strategies

## Flutter
In Flutter, multithreading is managed using Futures to handle asynchronous tasks efficiently without blocking the main UI thread. Since Flutter operates with a single-threaded UI model, executing time-consuming operations directly on the UI thread can lead to unresponsiveness. Futures in Dart represent asynchronous computations, allowing developers to initiate tasks like network requests or file I/O operations without stalling the UI. Dart's concurrency model uses isolates for parallel execution, where each isolate has its own memory heap, avoiding the complexities of shared memory multithreading. In the project we have multiple Future calls and implementations. However, the most used one is for the register, login and logout repository where we manage the connections

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Futures%20in%20flutter.png" alt="Futures user_repo" width="770">

The code above is the interface for all of the functions in the `firebase_user_repo.dart` this is a repository that manages the connection to firebase for the user register, login and upload necesities. The code below is the Future implementation for the `SignIn` method.

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Future%20Examplo.png" alt="Sign in future" width="770">

## Swift

# Implemented Caching Strategies
## Flutter
## Swift

# Repositories
**Flutter:**
* [Flutter Repository](https://github.com/ISIS3510-Seccion-2-Grupo-21/resq-flutter)
* [Flutter Backlog](https://github.com/orgs/ISIS3510-Seccion-2-Grupo-21/projects/7)

**Swift:**
* [Swift Repository](https://github.com/ISIS3510-Seccion-2-Grupo-21/ResQ-Swift)
* [Swift Backlog](https://github.com/orgs/ISIS3510-Seccion-2-Grupo-21/projects/9)

# Ethics Component
[Ethics Video]()

