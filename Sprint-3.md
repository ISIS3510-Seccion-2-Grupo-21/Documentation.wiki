# Implemented Business Questions
Implemented 6 business questions (BQ). These questions are different from the BQs from the Sprint 2
* Type 4: What are the most recurrent emergencies reported by the users in the last month?

![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Word%20Cloud.png)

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
We implemented an eventual connectivity strategy using the `connectivity_plus` package to monitor and respond to changes in the device's network status. Upon initialization, the app immediately checks for internet connectivity and dynamically updates its UI based on the `_isConnected` state, which is updated in response to connectivity changes. If no internet connection is detected, a message indicating the absence of internet is displayed; otherwise, the app proceeds to the LoginProcess screen, assuming internet connectivity. Firebase services are initialized at the application's entry point `(main() method)`, preparing the app to interact with Firebase services like authentication.

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/No%20Connection%20Screen.png" alt="Eventual Connectivity Screen" width="200" />

<img src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/Checking%20for%20internet%20clas.png" alt="Eventual Connectivity code" width="770" />


## Swift

# Implemented Local Storage Strategies
## Flutter
## Swift

# Implemented Multi-Threading Strategies
## Flutter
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

