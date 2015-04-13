![http://i.imgur.com/42aQhMD.png](http://i.imgur.com/42aQhMD.png)

#Use Cases and Diagram(on progress 03/14/15,21:56)

# Use Cases #

## Use Case 1 ##

**Name:** Register

**Actor:** Guest

**Goal:** Registering to the system

**Preconditions:**
  * Guest must have an email address.
  * Selected username must be unique.
**Steps:**
  * Guest enters email address, username and a password.
  * Guest confirms his/her account by link or confirmation code sent by the system.
**Postconditions:**
  * Guest becomes a user.
  * User can login by username and password.

## Use Case 2 ##

**Name:** Login

**Actor:** Registered User

**Goal:** Logging into the system

**Preconditions:**
  * User must have a registered account.
**Steps:**
  * User enters his/her username and password.
  * System checks the information.
**Postconditions:**
  * If username and password are correct, user logs in, else it is asked to the user to reenter the information.

## Use Case 3 ##

**Name:** Create Story

**Actor:** Registered User

**Goal:** Creating, Editing and Sharing the Story

**Preconditions:**
  * User must login to system.

**Steps:**
  * Registered user enters the “write” tab.
  * Registered user writes the new story with title.
  * Registered user is able to customize the content with text processing tools(e.g italics, bold, underline) .
  * Registered user tags the story with the label, labels have the limit of 10 numbers.

**Postconditions:**
  * User can read the story.
  * User can comment about the story.
  * User can report the story.
  * User can search the story with title and the tags.

## Use Case 4 ##

**Name:** Search

**Actor:** Registered User, Guest

**Goal:** Search the stories by keyword(s)

**Preconditions:** None

**Steps:**
  * User/guest enters the keywords related to stories wanted.
  * System brings the stories that include the keywords or tagged by them by using a specific search algorithm.

**Postconditions:**
  * User/guest sees the stories related to keywords.

## Use Case 5 ##

**Name:** Vote

**Actor:** Registered User

**Goal:** Vote the stories

**Preconditions:**
  * There must be at least one story in the system.

**Steps:**
  * User opens the story that s/he wanted to vote.
  * System updates the rate of the story.

**Postconditions:**
  * System shows the updated rate of the story.

## Use Case 6 ##

**Name:** Read a Story

**Actors :** Registered User , Guest

**Goal :** Reading the Content

**Preconditions :**
  * System must have at least 1 -one- story.

**Steps :**
  * A story shall be demonstrated to the user

**Postconditions:**
  * Registered user is able to rate the story
  * Registered user is able to report the story
  * Promoted user is able to delete the story if she decides it is not appropriate

## Use Case 7 ##

**Name :** Report a Story

**Actors :** Registered Users

**Goals :** Reporting inappropriate content

**Preconditions :**
  * User must be logged into the system.

**Steps :**
  * User opens the story s/he wants to report.
  * User presses the “report” button.
  * System updates the report number of the article

**Postconditions :**
  * The user that posted the reported story gets notified by the system via e-mail.
  * Stories that has been reported certain times gets deleted from the system.

## Use Case 8 ##

**Name :** Modify a Story

**Actors :** Promoted Users / Writer of the story

**Goals :** Modifying an existing story

**Preconditions :**
  * User either has to be a promoted user or has to be the owner of the story.
  * User has to be logged into the system.

**Steps :**
  * User opens the story s/he wants to modify
  * User presses the modify button
  * An editing page opens
  * User makes the modifications s/he desires
  * User presses save button

**Postconditions:**
  * Modified version of the story replaces the old version.


## Use Case 9 ##

**Name :** Profile Management

**Actors :** Registered User

**Goal :** Modify the personal information

**Preconditions :**
  * User must be logged in.

**Steps :**
  * User enters his/her profile page.
  * User makes changes that he/she wants(i.e. change password, link/unlink other social media account, change privacy settings, add/change profile picture etc.)
  * User saves changes by using a button.

**Postconditions :**
  * System updates user information.


## Use Case 10 ##

**Name :** Pick of the Day

**Actors :** Registered User , Guest

**Goals :** Promoting Valuable Story and Catching Attention of the User

**Preconditions :**
  * There must be at least one story in the system.
  * User must be logged in.

**Steps :**
  * After login, the pick of the day story must be shown to the user.

**Postconditons :**
  * User reads a story


## Use Case 11 ##

**Name :** Recommendations

**Actors :** Registered User , Guest

**Goals :** Demonstrating recommendation to the user

**Preconditions :**
  * User should read at least a story
  * The tags of the story used for another story which is read or rated by the registered user

**Steps :**
  * Unregistered/registered user reads a story
  * At the end of the story, system provides an “maybe you would like it also” title and some other content with the similar tags

**Postconditons :**
  * User can do the action according to registered, unregistered or promoted user.


## Use Case 12 ##

**Name:** Following a user

**Actors :** Registered User

**Goals :** Following a favored user according to his/her shared content.

**Preconditions :**
  * User should be logged into the system.

**Steps :**
  * User enters to the other user’s profile page whom he wants to follow.
  * User clicks to the follow button.

**Postconditions:**
  * Follow request appears as a notification via e-mail.
  * User either accepts or declines the request by clicking the associated button.

## Use Case 13 ##
**Name :** Rate a comment

**Actors :** Registered User

**Goals :** Rating/unrating an existing comment under a story

**Preconditions :**
  * There must be an existing comment under a story.
  * User must be logged into the system.
**Steps :** :
  * User clicks the like or dislike button next to the desired comment.
  * User may take their upvote or downvote back in the case of  a regret or mistake.

**Postconditions :**
  * The upvote and downvote numbers appears next to the comment.
  * Owner of the comment gets notified via e-mail.

## Use Case 14 ##
**Name :** Add a comment

**Actors :** Registered User

**Goals :** Adding a comment under an existing story

**Preconditions :**
  * There must be an existing story.
  * User must be logged into the system.

**Steps :**
  * User enters his/her comment to the comment bar under the story.
  * User clicks the send button.

**Postconditions :**
  * Owner of the story gets notified that his story gets a comment.
  * The comment gets recorded and gets displayed under the story.

## Use Case 15 ##
**Name :** Forgot Password

**Actors :** Registered User

**Goal :** Obtaining a new password

**Preconditions :**
  * User must have already taken a password beforehand.

**Steps :**
  * In the login page, user clicks the “forgot password” button.
  * The page gets directed to the password update page.
  * User enters his e-mail address which s/he had used for registering.
  * User enters the new desired password into the “new password” tab.

**Postconditions :**
  * The password gets updated in the system.
  * Verification e-mail is sent to the user.
  * User starts using the system after clicking the verification link.

## Use Case 16 ##

**Name:** View Story

**Actor:** Unregistered User

**Goal:** Reading a story

**Preconditions:**
  * There must be at least 1 -one- story on the system
**Steps:**
  * Unregistered user enters the system
  * Unregistered user should choose a story to read
**Postconditions:**
  * Recommendations shall be demonstrated to the unregistered user
  * Unregistered user is able to report the content if it is not appropriate