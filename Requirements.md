## Summary ##
This project aims to develop an application that provides a platform for sharing information about cultural heritage. Users' contributions, whether it be text, audio or video, will be categorized by the region and the culture it is inherited from. Since this is intended to be a crowd-sourcing project, in order to encourage participation and increase contribution, all content will be added and controlled by the users themselves. The users will be able to interact with other users and their content so that multiple perspectives on relevant concepts will be allowed. The application will be designed to provide both a Web based and an Android based platform.

## Background ##

In general this project consists of two main components from the view of a user:

  * A web application that allows the users to browse, read and share stories about cultural aspects.
  * A mobile application which has more or less similar functions to the web application.

These two components mentioned, builds up a platform in which people shall be able to browse some content about cultural heritage which are shared from other people, read stories that involves media such as pictures, videos, and similar web content.

People shall be able to register as a user of this system to put some content into that and also follow other users to indicate that they are interested to materials that other people have shared. Besides following a user provides regular info about the content which is posted by the followed user.

Users shall tag the content they are posting to make their post easily findable and categorizable. In addition to it users may edit any of the stories which are posted by another person initially to modify, improve or fix them.

## Glossary ##
  * User: A person that has authority to use application, or system.
  * Non-registered user: A user which anonymously uses the system with some restrictions.
  * Registered user: A user which uses the system with his/her account to gain more privilege.
  * Promoted user: A user has authority on the system.
  * Story: A story is a text which tells about an event or an entity about a culture.
  * Story owner: A user who have created respective story.
  * The website : A website which users use to access to system from a internet browser.
  * The mobile application: An application which is installed on a mobile devices which users use to access to system.

## Requirements ##
  * 1 Functional Requirements
    * 1.1 Sign Up & Account Management
      * 1.1.1 Only registered users shall be able to make changes on the content of the system.
      * 1.1.2 For registration, a user shall provide a username, a valid e-mail address and a password.
      * 1.1.3 The registration is not required payment.
      * 1.1.4 A registered user shall be able to change his/her password, or e-mail address later.
      * 1.1.5 A registered user shall be able to reset her password via her e-mail if he forget her password.
      * 1.1.6 A user shall be able to register via their social network profiles, like Twitter, Facebook.
    * 1.2 Contribution
      * 1.2.1 Creating a new Story
        * 1.2.1.1 Only registered users shall be able to create a new story.
        * 1.2.1.2 A story shall have a title which represents the content.
        * 1.2.1.3 A story shall be able to contain third party references.
        * 1.2.1.4 A story shall have one or more tag about its content.
        * 1.2.1.5 A story shall have one or more location info.
        * 1.2.1.6 A story shall have one or more history info.
        * 1.2.1.7 A story shall be able to contain image and video.
      * 1.2.2 Modifying an existing story
        * 1.2.2.1 A story owner or promoted user shall be able to edit any existing story.
        * 1.2.2.2 A story owner or promoted user shall be able to revert a modification on existing story.
        * 1.2.2.3 A story owner or promoted user shall be able to add/remove tags of an existing story.
        * 1.2.2.4 A story owner or promoted user shall be able to change the title of an existing story.
        * 1.2.2.5 A story owner or promoted user shall be able to mark as inappropriate for children id it is necessary.
        * 1.2.2.6 A user shall be able to change location and history information of an existing story.
      * 1.2.3 Feedback
        * 1.2.3.1 A registered user shall be able to comment on an existing story or comment.
        * 1.2.3.2 A comment shall be able to contain text, image, video and third party references.
        * 1.2.3.3 A registered user shall be able to mark an existing story or comment as liked or disliked.
        * 1.2.3.4 A registered user shall be able to report a story as spam, advertisement etc. to help to remove it.
    * 1.3 Searching and Filtering
      * 1.3.1 A user shall be able to search all stories according to title, content, tag, location and history information with keywords.
      * 1.3.2 A user shall be able to filter a search result according to tags, location and history information.
      * 1.3.3 A user shall be able to explicitly include contents which are inappropriate for children while searching.
    * 1.4 Social
      * 1.4.1 A user shall be able to share a story via e-mail or popular social platforms.
      * 1.4.2 A registered user shall be able to follow another user.
    * 1.5 Recommendations
      * 1.5.1 The home page should present trending (new and popular) stories.
      * 1.5.2 The home page should present trending stories about user's location.
      * 1.5.3 The home page should present most related stories to registered user's most recent search.
      * 1.5.4 Each story page should present most related stories according to tags and locations.
    * 1.6 Tagging
      * 1.6.1 Tags shall be unambiguous. The ambiguity should be prevented by using parenthesized short description to make unique the tag.
      * 1.6.2 Each tag shall have its own page.
        * 1.6.2.1 Tag page should presents most popular and highest rated stories.
        * 1.6.2.2 Tag page should list other tags according to the relations of them.
        * 1.6.2.3 Tag page shall contain an description text to give organized information about the tag and related tags.
      * 1.6.3 Promoted users shall be able to merge tags.
      * 1.6.4 Promoted users shall be able to mark two or more tag as synonym.
    * 1.7 Mobile Application
      * 1.7.1 The mobile application should have all functional features of the website.
  * 2 Nonfunctional Requirements
    * 2.1 Availability
      * 2.1.1 The website should support most recent versions of Google Chrome, Mozilla Firefox, Opera, Internet Explorer, Safari browsers.
      * 2.1.2 The mobile application should support Android OS.
        * 2.1.2.1 The application should support the latest API level. Current maximum API level is 22. (updated on March 15, 2015)
        * 2.1.2.2 The lowest API requirement is the highest non-obsolete API version which supports at least 90% of Android user-base according to [the dashboard on Android.com](https://developer.android.com/about/dashboards/index.html) Current minimum API level is 15. (updated on March 2, 2015)
    * 2.2 Security
      * 2.2.1 The system should use a hash function which will be determined later to store users passwords.
      * 2.2.2 Accessing private data of a user shell be required authentication of the user.