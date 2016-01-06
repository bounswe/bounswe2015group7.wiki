# Compilation
* Download and install Android Studio (http://developer.android.com/sdk/index.html)
* Import sculture-android project on Android Studio.
* Modify base API url on app/build.gradle according to your REST server
* Sync gradle files.
* If the Android Studio warns about missing dependencies, follow the given steps to install them.
* Click RUN button.
* Select a device or an emulator.
* The application will be started on device or emulator.

After this point the environment for this project is ready, if you prefer, you can use command line tool gradlew on project root to perform compilation, testing, and installing.
* ./gradlew installProductionDebug : Installs the application on connected devices and emulators.
* ./gradlew assembleDebug : Generates an APK file on app\build\outputs\apk
* ./gradlew connectedCheck : Performs all UI tests on all connected devices and emulators

# Testing
Generally Android application does not use traditional JUnit tests. They uses special UI test to automatically perform touch screen events.
There is some assumptions which UI test assumes. Thus before running testing, prepear the database and 
TestConstants.java file accordingly.

* Create two user on database, TEST_BOT_1 and TEST_BOT_2
* TEST_BOT_1 does not have any stories
* TEST_BOT_2 has a story.
* TEST_BOT_1 does not follows TEST_BOT_2
* The tags which used by TEST_BOT_1 and TEST_BOT_2 is different than each other, and there is no other user which uses them.
* Modify TestConstants.java on sculture-android/app/src/androidTest/java/tr/edu/boun/cmpe/sculture
* Run ./gradlew connectedCheck command while an emulator or a device is connected to the PC.
* Tests ensures that the database is returned its initial state.
* If there is failed test, be sure the assumptions still valid.

# USAGE
The starting screen of the application has three tabs.
* Home: This is where trending stories and the stories similar to the previously liked stories are listed. If the user has not signed in, only trending stories listed.
* Subscription: This is where the latest stories of the followed users are listed if the user is signed in.
* Profile: If the user is signed in, stories of the user is listed here.

### Searching
* While on the one of the three tab of the main page, a magnifier icon is visible on the top of the screen.
* Clicking this magnifier icon.
* Write keyword and click enter or magnifier icon on the keyboard.
* The search results are listed.
* You can click to a story to open it.
* By clicking back button you can return main screen.

### Log in
* If the user is not signed in Profile tab of the Main screen shows "LOGIN/REGISTER" button.
* Click "LOGIN/REGISTER" button
* If you have an account, enter email address and password and click LOGIN button.
* The errors will notify about, wrong password, account not exist etc.

### Registration
* If you don't have an account, click "DON'T HAVE ACCOUNT? CLICK TO REGISTER" on Login screen.
* Enter username, email address, and password fields.
* Username is not required to be unique.
* Email address should be unique.
* Click REGISTER button.
* The errors will be placed on related field.
### Log out
* While on the main screen,
* Click the three dots on the top.
* Select log out.

### Story viewing
* The locations of stories are listed
 * Home tab of main screen (trending, similar to liked)
 * Subscription tab of main screen (latest stories from followed user)
 * Profile tab of main screen (latest stories of you)
 * Search screen from main screen
 * Profile of an other user
 * Tag description screen
* On a story list, click story to open it.
* The title of the story is on top of the page.
* Username of the owner with last update date on bottom of the story.
* Tags of the story on the on left bottom of the story.
* Main body of the story is on the middle.
* The images of the story on the bottom (if there is any)

### Voting
* Navigate to the story
* You can vote by clicking thumb up and thumb down images.

### Commenting
* Navigate to the story
* You can write a comment on the text field on the bottom of the story.
* By clicking the comment button, the comment is sent.

### Editing comment
* Navigate to the story
* Find a comment which is sent by you.
* Click Edit text.
* Change the text and click save.

### Reporting a story
* Navigate to the story
* Click three dots on the top of screen.
* Click Report button.

### Deleting a story
* Navigate to the story which is owned by you.
* Click three dots on the top of screen.
* Click Delete button.
* Confirm dialog

### Viewing profile of a user.
* Navigate to a story of the user or a story the user commented.
* Click the username of the user.

### Following / Unfollowing a user
* Navigate to the profile page of the user.
* Click Follow/Unfollow button.

### Navigating tag description
* Navigate to a story which consists the tag.
* Click the tag.

### Edit a tag description.
* Navigate to a tag description.
* Click to the edit button on the top of screen.
* Enter a new description, or modify the existing one.
* Click save button.

### Creating a new story.
* Click the button with pencil image on the main screen.
* Enter title of the story
* Enter Story content.
* Enter tags. Click , after each tag.
* Add an image by clicking ADD IMAGE button.
* Remove an image by clicking trash bin sign on it.
* Click SAVE.

### Edit a story
* Navigate to the story which is owner by you.
* Click three dots on the top of screen.
* Click Edit button.
* Modify the content and submit it with the same steps on the creation.





