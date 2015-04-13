### Sequence Diagram 1 ###

**Name:** Register

**Actor:** Guest

**Goal:** Registering to the system

**Example Steps:**

  * Guest finds the website and is interested in registering in the system.
  * He enters the "Sign Up" tab.
  * Guest enters his email address, username and password and creates an account.
  * Guest gets redirected to the homepage.


**Postconditions:**
  * Guest will become a registered user.
  * As a user, he can now login with is username and password.

![http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-1.png](http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-1.png)

### Sequence Diagram 2 ###

**Name:** Create Story

**Actor:** Registered User

**Goal:** Creating, Editing and Sharing the Story

**Preconditions:**

  * User must login to system.

**Example Steps:**

  * Registered user logs in to the system with his username and password.
  * Registered user enters the "Create Story" tab.
  * Registered user writes a new story with a title.
  * Registered user is able to customize the content with text processing tools (e.g italics, bold, underline).
  * Registered user tags the story with appropriate labels (which have a limit of 10 numbers).

**Postconditions:**

  * User can read the story.
  * User can comment on the story.
  * User can report the story.
  * User can search the story with title and tags.

![http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-2.png](http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-2.png)

### Sequence Diagram 3 ###

**Name:** Login, Search, View a Story, Comment and Report

**Actor:** Registered User

**Goal:** Logging into the system, searching stories by keyword(s), viewing the content, voting the stories, reporting inappropriate content, adding a comment under an existing story

**Preconditions:**

  * User must have a registered account.
  * System must have at least one story.

**Example Steps:**

  * User enters his/her username and password.
  * System checks the information.
  * If username and password are correct, user logs in, else it is asked to the user to reenter the information.
  * User/guest enters the keywords related to the stories wanted.
  * System brings the stories that include the keywords or tagged by them by using a specific search algorithm.
  * User opens the story that s/he wants to vote and upvotes/downvotes it.
  * System updates the rate of the story.
  * User opens the story s/he wants to report.
  * User presses the “report” button.
  * System updates the report number of the article.
  * User enters his/her comment to the comment bar under the story.
  * User clicks the send button.

**Postconditions:**

  * User logs in to the system (if username and password is correct).
  * User/guest sees the stories related to searched keywords.
  * System shows the updated rate of the stories.
  * The user that posted the reported story gets notified by the system via e-mail.
  * Stories that has been reported certain times gets deleted from the system.
  * Owner of the story gets notified that his story gets a comment.
  * The comment gets recorded and gets displayed under the story.


![http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-3.jpg](http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-3.jpg)

### Sequence Diagram 4 ###

**Name:** Profile Management

**Actors:** Registered User

**Goal:** Modify personal information

**Preconditions:**

  * User must be logged in.
  * User enters his/her profile page.
  * User makes the desired changes (i.e. change of password, link/unlink other social media account, change privacy settings, add/change profile picture etc.).
  * User saves the changes by using the save button.

**Postconditions:**

  * System updates user's new information.

![http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-4.png](http://wiki.bounswe2015group7.googlecode.com/git/images/sequence-diagram-4.png)