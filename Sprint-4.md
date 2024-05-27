# Value Proposal

# Micro Optimizations 
## Flutter
## Swift
### Allocation Optimization

By creating a reusable setMessageData function, the code avoids duplicating the logic for setting message data in Firestore. This reduces the risk of memory allocation and performance issues related to redundant code execution, as when the same logic is repeated in multiple places, the program might allocate memory for similar objects or variables multiple times, leading to increased memory usage. By centralizing the Firestore write logic, we ensure that only the necessary objects and memory allocations are created and reused efficiently.

#### Before
This is the code and profiling measures found before implementing the optimization
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/OptimizationBAllocation.png)
#### After
This is the code and profiling measures found after implementing the optimization
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/OptimizationAAllocation.png)


# Implemented Features
* OnBoarding Screens
* Sign up
* Reset password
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
* Report MAAD Case
* Newsletter stack

# Ethics Video
[Ethics Video](https://uniandes-my.sharepoint.com/:v:/r/personal/s_latorre_uniandes_edu_co/Documents/Ethics%20Video%204.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=BY0o6i)