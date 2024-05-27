# Value Proposal

The app distinguishes itself through its comprehensive integration and centralization of safety functionalities, providing a unified and dependable platform for efficient emergency communication, surpassing alternatives like WhatsApp or email commonly utilized for such purposes. While conventional messaging platforms offer fundamental communication channels, our app surpasses them by providing dedicated features specifically crafted for campus safety. Through consolidating all safety functions into a single app, we ensure students have convenient access to crucial tools, including reporting emergencies to the student brigade, filing MAAD cases, and receiving timely evacuation notifications. Emphasizing user-friendly design and reliability, our app offers an intuitive interface guiding users effortlessly through the reporting process, a departure from traditional platforms that lack specialized emergency features. By uniting all safety-related activities in one platform, our app improves coordination and response times, empowering university authorities and emergency responders to address incidents promptly. Whether reporting incidents, receiving real-time evacuation updates, or accessing vital safety information, our app emerges as a comprehensive solution prioritizing the safety and well-being of the university community.

# Strategies Implemented

In order to guarantee an optimal user experience, we have defined several sets of strategies to handle situations where the internet connection in the user’s device is lost:
* We have restricted the use of features that obligatorily need to connect to the server to only usable when the device is connected to internet. This to ensure that in case the user has no internet and tries to make use of one of the internet-only features, the app does not fulfill the petition and avoids malfunctions or crashes.
* We have created an asynchronous task that constantly checks the quality of the internet connection and informs the user with messages in multiple views whenever their connection is lost or unable to complete the requirements. This guarantees that the user always knows when they have internet, and thus know which features are not available in this state.
* We have saved in the device’s temporal storage some important information of the app (information that is originally found in the servers). This way, the recent data will be saved in the device whenever a petition is successfully answered, and in case the internet connection is lost, the application can check for information available in the cache to ensure that, even if the data is not real-time, the user can make use of some of the features and views.
* We have decided to store the user profile information in local storage. This is because each new application launch requires this data, which persists over time. It is particularly crucial as logging in is necessary for using other features of the application. Therefore, it is ideal to have this data stored locally to mitigate cases where the application needs to be used offline. Additionally, the application is intended for only one user per device. Profile information will be saved privately, while the profile picture will be saved publicly in the device's library. On the other hand, we have decided to save the reports made by the user in the local storage, so that this information is always available to them.
* We implement the network monitor in the application, allowing it to detect real-time changes in the device's network connection. We also handle the sign and login process in a worker thread to ensure the main thread is not blocked by this petition, and if something goes wrong during the action the application will not crash automatically, leaving some space to handle the error appropiately. This multithreading strategies help us to process complex activities while not blocking the GUI, thus improving considerably the user experience.
* Regarding the caching strategies, we have implemented three functionalities focused in enhancing the user experience and maintaining the application's usability during non optimal contexts. In first place, we have implemented the function to save the login credentials temporarly in the device (at the choice of the user), ensuring that the login process is fast and less tedious compared to having to manually input the credentials. The second feature is focused in maintaining the 'News' feature functional even when the internet connection is down. This is accomplished by saving in cache the most recent snapshot that has been succesfully retrieved from the server; this way, the user will always be able to see some recent news, even if they are not the real time data. Naturally, once the internet connection is reestablished, the application will bring those news to keep the user as updated as possible. Finally, we have enabled the possibility to save the filled reports information in cache, so that if the user is not able to send the report, or the process is not completed succesfully, the information typed in will remain filled to try again without having to input everything a second time.


# Business Questions
These are the business questions defined and implemented for Sprint 4
* Type 2: Where is the las emergency reported?
* Type 2: Where is the nearest emergency point from my location?
* Type 3: What is the average time that takes a user to log into the application?
* Type 3: What os is used the most to report an emergency?
* Type 4: How Many MAAD reports are doing the users per week?
* type 4: What is the main cause of MAAD reports in the last month?
<img width="1069" alt="image" src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/tipos%20de%20reportes%20MAAD.png">

# Micro Optimizations 
## Flutter
### Removing un used imports
Removing unused imports a micro-optimization because, it doesn't significantly affect the runtime performance of the code. It mainly influences the compilation process and code readability. While it may slightly enhance compile-time efficiency by reducing unnecessary dependencies for the compiler to analyze, its primary advantage lies in improving code clarity and maintainability.
Changes:
<img width="1075" alt="image" src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/assets/78159223/1740dc5f-79d9-4084-8e32-dad11da39973">
<img width="1082" alt="image" src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/assets/78159223/eb335fb7-edbe-40e6-a0c6-6c612443d091">
<img width="1069" alt="image" src="https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/assets/78159223/bb0dc349-74b7-43af-bb02-3240ee8470dd">


## Swift
### Allocation Optimization

By creating a reusable setMessageData function, the code avoids duplicating the logic for setting message data in Firestore. This reduces the risk of memory allocation and performance issues related to redundant code execution, as when the same logic is repeated in multiple places, the program might allocate memory for similar objects or variables multiple times, leading to increased memory usage. By centralizing the Firestore write logic, we ensure that only the necessary objects and memory allocations are created and reused efficiently.

#### Before
This is the code and profiling measures found before implementing the optimization
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/OptimizationBAllocation.png)
#### Profiling
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/0b2ed072fb301b0b747e3eadf512b91564dd0ae2/Sprint%203/WhatsApp%20Image%202024-05-27%20at%202.48.15%20AM.jpeg)
#### After
This is the code and profiling measures found after implementing the optimization
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/master/Sprint%203/OptimizationAAllocation.png)
##### Profiling
![imagen :D](https://github.com/ISIS3510-Seccion-2-Grupo-21/Documentation/blob/0b2ed072fb301b0b747e3eadf512b91564dd0ae2/Sprint%203/WhatsApp%20Image%202024-05-27%20at%202.48.16%20AM.jpeg)

As it is possible to appreciate, when implementing the micro optimization, the number of elements of 'UITraitCollection' (which are the ones created when defining a UI element) is significantly reduced both persistently and transient, thus resulting in a reduction of the allocated memory by around 0.7 Mib. This is because, instead of creating new objects everytime an UI element is asked for, the application recycles them whenever it is possible, saving considerable memory.
 
# Implemented Features
* OnBoarding Screens (Sprint 2)
* Sign up (Sprint 2)
* Reset password (Sprint 4)
* Log In (Sprint 2)
* Register (Sprint 2)
* Select Role (Sprint 2)
* Select Profile Picture (Sprint 3)
* Log In with Microsoft Account (Sprint 3)
* Log Out (Sprint 2)
* Map Location (Sprint 3)
* Chat Implementation (Sprint 3)
* Chat history (Sprint 3)
* Sending images through chat from gallery or camera (Sprint 4)
* Chat with AI (Sprint 4)
* Enable and disable alerts (Sprint 4)
* Shake for panic (Sprint 3)
* Report MAAD Case (Sprint 4)
* Newsletter stack and detail (Sprint 4)

# Ethics Video
[Ethics Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_latorre_uniandes_edu_co/EQHQsDunXn1Ooe9XbVXQoUkBPYzoZYBgSWr3cMnyIMUs7A?e=Q0lkmG)