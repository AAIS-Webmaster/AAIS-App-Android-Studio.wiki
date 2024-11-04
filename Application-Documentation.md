1. Integrating Firebase Database
Steps to Integration Firebase Database in Android Studio:
1.	Create a Firebase Project:
•	Go to the [Firebase Console](https://firebase.google.com/).
•	Click on "Add Project" and follow the instructions to create a new Firebase project.
2.	Add Firebase to Your Android App:
•	In the Firebase Console, go to your project.
•	Click on the "Add App" button and select "Android".
•	Enter your Android package name, app nickname, and the SHA-1 key (optional but recommended for Firebase Authentication).
•	Download the ‘google-services.json’ file and place it in the app directory of your Android Studio project.
Configure Firebase in Android Studio
1.	Add Firebase SDK to Your Project:
•	Open the build.gradle file for your project (Project-level file) and make sure you have the following classpath:

•	Open the build.gradle file for your app module (App-level file) and add the following at the bottom:
2.	Add Firebase Realtime Database Dependency:
•	In the build.gradle file (App-level), add the dependency for Firebase Realtime Database:
•	Sync your project with Gradle files to ensure the dependencies are added correctly.
Update Firebase Rules
•	To make sure that your Firebase database allows read and write access during development, go to the Firebase Console, and update the database rules:
•	Important: Ensure you secure these rules before deploying your app to production by setting up appropriate authentication.









Android Studio Code
Here's a detailed explanation of your `MyDatabaseHelper` class, which is designed to handle database operations using the Firebase Realtime Database in your application:
1. Class Structure and Initialization
- Firebase Initialization: The class initializes a connection to a specific Firebase Realtime Database instance by creating a reference to the root node of the database.
- Callback Interfaces: It defines multiple callback interfaces to handle asynchronous operations, such as retrieving announcements, sessions, chat messages, and image URLs, and handling errors.
2. Announcement Operations – Used in Announcement_Page
- Adding Announcements: It includes a method that allows you to add announcements to a specific category in the Firebase database. Each announcement entry contains fields like the title, description, and date.
- Retrieving Announcements: Another method retrieves all announcements under a specific category using a callback interface. It converts the Firebase data into a list of `Announcement` objects and provides this list through the callback.
- Deleting Announcements: The class also has a method for deleting specific announcements by matching their title, description, and date to ensure that only the targeted announcement is removed.
3. Session Operations – Used in Home_Page, Session_Page, Session_Details_Page
- Adding Sessions: The class supports adding session details to the database. Each session is stored with information like track, name, date, start and end times, location, and details of associated papers.
- Retrieving Sessions: It retrieves session details and converts them into a list of `Session` objects. It handles potential parsing errors for date and time fields to ensure that the data is correctly processed.
- Deleting Sessions: There is also a method to delete a session based on its name, date, start and end times, and the session chair, ensuring that the deletion is precise.
4. Announcement Seen Status – Used in All Pages (Activities)
- Updating Seen Status: This method stores a status indicating whether a user has seen the latest announcements. It uses the user’s email (with special characters replaced) as a key to keep track of this status.
- Fetching Seen Status: It also provides a way to fetch the seen status for a particular user, using a listener to handle real-time updates.
- Removing All Seen Statuses: The class includes a method to clear the seen status for all users in the database.


5. Message and Header Management – Used in the Group_Chat_Page
- Adding Messages: The class supports adding messages to the chat section of the database, storing details like message text, sender name, email, and timestamp.
- Adding Headers: It provides functionality to add date headers to the message list to separate messages by the date they were sent.
- Retrieving Messages: The retrieval method processes both messages and date headers from the database, ensuring that they are correctly formatted and ordered for display in the chat.
6. Image URL Operations – Used in the Home_Page
- Fetching Image URLs: A separate callback interface is defined to retrieve image URLs, which can be used to load profile images or other visual elements within the app.
7. Error Handling
- Comprehensive Error Handling: Each database operation is wrapped with error handling to manage exceptions and database errors, ensuring the app responds appropriately to issues like network failures or data inconsistencies.

This structure is designed to be modular and efficient, making it easy to handle different data types and maintain the app’s responsiveness by using asynchronous calls. It leverages Firebase Realtime Database’s capabilities to handle real-time data synchronization across users and devices.
 
2. Integrating LinkedIn Sign-In
To integrate LinkedIn Sign-In into your app, here are the step-by-step instructions you can follow:
1. Create a LinkedIn App
•	Go to the [LinkedIn Developer Portal](https://www.linkedin.com/developers/) and log in with your LinkedIn account.
•	Click on "Create App" and fill out the required details such as the app name, company, and app description.
•	Once the app is created, note down your Client ID and Client Secret as you'll need them for the authentication process.
2. Configure the App Settings
•	Under the "Auth" tab, set the Redirect URI to the URL that LinkedIn will redirect to after user authentication. This should match the URL you have configured in your app.
•	Add the required LinkedIn OAuth Scopes for your app. Based on your limitations, you can use:
o	openid
o	profile
o	w_member_social
o	email
•	Ensure that your scopes are properly set up, as they define what information you can request from LinkedIn.
Android Studio Code - All the code is located within the Sign_in_Page in Android Studio. The configurations, including the client ID, client secret, redirect URL, and other parameters, are defined in the LinkedInConstraints class. If the new team decides to create a new LinkedIn project, they can follow the same process, only needing to update the values in the LinkedInConstraints class. The code retrieves the user's name, email, and profile picture to display on the application. These details are then stored in a class (UserProfile) that is accessible across all pages of the application.
3. Integrating Google Sign-In
•	Detailed information can be found in this [[YouTube video](https://www.youtube.com/watch?v=suVgcrPwYKQ)] and the corresponding [[GitHub repository](https://github.com/bimalkaf/Android_LoginUI/tree/login_with_google)].
•	Android Studio Code - All the code is located within the Sign_in_Page in Android Studio.

 
 
4. System Architecture
















![Documentation](https://github.com/user-attachments/assets/e8ad3841-f294-4bd5-b6e5-91963365305c)




 
4.1 Explanation
This diagram illustrates all the pages within the Android Studio prototype of the ACIS Conference Management Application. It highlights key features such as the ability to add or remove sessions, and manage announcements. The diagram also includes the structure of the Firebase Database, showcasing different tags like ‘Session’ and ‘Announcement’. It categorizes the features and pages accessible to all users, as well as those restricted to the admin. Additionally, it represents the app's external integrations, such as fetching information from the ACIS website and the connection with the local calendar for adding or removing sessions.