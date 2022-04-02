# Table of Contents
* ## [Glossary](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#glossary-1)
* ## [1 Functional Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#1-functional-requirements-1)
  * ### [1.1 User Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#11-user-requirements-1)
    * [1.1.1 Account Management](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#111-account-management)
    * [1.1.2 Interactions Between The Users and Forum](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#112-interactions-between-the-users-and-forum)
    * [1.1.3 Interactions Between The Users](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#113-interactions-between-the-users)
    * [1.1.4 Interactions Between The Users and the Chatbot](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#114-interactions-between-the-users-and-the-chatbot)
  * ### [1.2 System Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#12-system-requirements-1)
    * [1.2.1 Accounts](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#121-accounts)
    * [1.2.2 Doctor verification](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#122-doctor-verification)
    * [1.2.3 Reputation System](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#123-reputation-system)
    * [1.2.4 Forum](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#124-forum)
    * [1.2.5 Chatbot](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#125-chatbot)
    * [1.2.6 Home Feed](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#126-home-feed)
    * [1.2.7 Messaging](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#127-messaging)
    * [1.2.8 Account Suspension](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#128-account-suspension)
    * [1.2.9 Notifications](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#129-notifications)
* ## [2 Non-Functional Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#2-non-functional-requirements-1)
  * ### [2.1 Security](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#21-security-1)
  * ### [2.2 Response](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#22-response-1)
  * ### [2.3 Availability](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#23-availability-1)
  * ### [2.4 Reliability](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#24-reliability-1)
  * ### [2.5 Privacy](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#25-privacy-1)

# Glossary

- **_admin_**: Any user who monitors and moderates the content on the app.

- **_author_**: The user who is the creator of a post.

- **_comment section_**: The section of a post/comment where the comments on that post/comment are located.

- **_content labels_**: Any medical label that may be relevant to the content of a post and not a field label (i.e. diseases, symptoms), for example DBpedia or any other ontology.

- **_doctor_**: Any registered user who has verified that they are a doctor.

- **_field label_**: Labels for medical fields.

- **_label type_**: Post-type, field or content.

- **_post preview_**: A card containing the title, upvote & comment counts and brief of a post.

- **_post-type labels_**: Information, experience, advice, question.

- **_registered user_**: Any user who created an account.

- **_searchable_**: Usernames, content labels, field labels, post type labels, strings, location.

- **_suggestion list_**: A scrollable dropdown list of searchables.

- **_trending post_**: Posts that recieved the most upvote in last 30 days.

- **_user_**: Any type of user.

# 1 Functional Requirements

## 1.1 User Requirements

### 1.1.1 Account Management

* 1.1.1.1 Unregistered users shall be able to create an account

* 1.1.1.2 Registered users shall be able to add information to their account

* 1.1.1.3 Registered users shall be able to change the information on their account

* 1.1.1.4 Registered users shall be able to remove information from their accounts

* 1.1.1.5 Registered users shall be able to verify that they are a doctor

* 1.1.1.6 Registered users shall be able to log in to their account

* 1.1.1.7 Registered users shall be able to log out of their account

* 1.1.1.8 Registered users shall be able to delete their account

* 1.1.1.9 Admins shall be able to delete an account

* 1.1.1.10 Registered users shall be able to turn off the messaging feature in order not to recieve any messages.

* 1.1.1.11 Registered users shall be able to turn off the notifications feature in order not to recieve any notifications related to posts.

### 1.1.2 Interactions Between The Users and Forum

* #### 1.1.2.1 Interactions Between the Users and the Searchbar

  * 1.1.2.1.1 Users shall be able to search for any number searchables

  * 1.1.2.1.2 Users shall be able to filter the suggested searchables

* #### 1.1.2.2 Interactions Between the Users and the Posts

  * 1.1.2.2.1 Registered users shall be able to create posts

  * 1.1.2.2.2 Registered users shall be able to edit their posts

  * 1.1.2.2.3 Registered users shall be able to delete their posts

  * 1.1.2.2.4 Admins shall be able to delete a post

  * 1.1.2.2.5 Users shall be able to view a post

  * 1.1.2.2.6 Registered users shall be able to comment on a post

  * 1.1.2.2.7 Registered users shall be able to edit their comments

  * 1.1.2.2.8 Registered users shall be able to delete their comments

  * 1.1.2.2.9 Admins shall be able to delete a comment

  * 1.1.2.2.10 Registered users and admins shall be able to upvote posts

  * 1.1.2.2.11 Registered users and admins shall be able to downvote posts

  * 1.1.2.2.12 Registered users and admins shall be able to unvote their votes from a post

  * 1.1.2.2.13 Registered users and admins shall be able to upvote comments

  * 1.1.2.2.14 Registered users and admins shall be able to downvote comments

  * 1.1.2.2.15 Registered users and admins shall be able to unvote their votes from a comment

### 1.1.3 Interactions Between The Users

* #### 1.1.3.1 Banning/Unbanning

  * 1.1.3.1.1 Admins shall be able to ban a registered user for a duration of their choosing

  * 1.1.3.1.2 Admins shall be able to unban a registered user

* #### 1.1.3.2 Messaging

  * 1.1.3.2.1 Registered users shall be able to send messages to each other

  * 1.1.3.2.2 Registered users shall be able to choose if they want to see the message sent to them

  * 1.1.3.2.3 Registered users shall be able to block another user

* #### 1.1.3.3 Reporting

  * 1.1.3.3.1 Registered users shall be able to report other registered users for spam

  * 1.1.3.3.2 Registered users shall be able to report other registered users for harassment

  * 1.1.3.3.3 Registered users shall be able to report posts or comments for misinformation

  * 1.1.3.3.4 Registered users shall be able to report posts or comments for content violating the app rules

  * 1.1.3.3.5 Registered users shall be able to report posts or comments for content mislabeling

  * 1.1.3.3.6 Admins shall be able to list reported posts along with their reason for reporting.

### 1.1.4 Interactions Between The Users and the Chatbot

* 1.1.4.1 Users shall be able to ask predetermined questions to the chatbot

* 1.1.4.2 Users shall be able to choose a predetermined answer to the follow-up questions of the chatbot

* 1.1.4.3 Users shall be able to acquire information from the chatbot depending on their answers to the questions asked by the chatbot.

## 1.2 System Requirements

### 1.2.1 Accounts

* #### 1.2.1.1 Account Properties

  * 1.2.1.1.1 Accounts shall have a unique username

  * 1.2.1.1.2 Accounts shall have a password

  * 1.2.1.1.3 Accounts shall have a unique email address if they have one

  * 1.2.1.1.4 Accounts shall have a unique phone number if they have one

  * 1.2.1.1.5 Accounts shall have an optional first name field

  * 1.2.1.1.6 Accounts shall have an optional last name field

  * 1.2.1.1.7 Accounts shall have an optional location field

  * 1.2.1.1.8 Accounts shall have an optional profession field

  * 1.2.1.1.9 Accounts shall have an optional profile picture

  * 1.2.1.1.10 Accounts shall have reputation points

  * 1.2.1.1.11 Accounts shall be deletable by their owner or an admin

  * 1.2.1.1.12 Accounts shall be suspendable by an admin

  * 1.2.1.1.13 Any data related to an account shall be deleted after an account is deleted

  * 1.2.1.1.14 Accounts shall have a history that keeps track of the posts visited by the owner of that account

  * 1.2.1.1.15 Accounts shall have a home feed

  * 1.2.1.1.16 For the pre-defined cases, accounts shall be able to send a revision request to be approved by the admin (will be referred in the relevant requirements)

* #### 1.2.1.2 Creating an Account

  * 1.2.1.2.1 Account creation process shall require a unique username

  * 1.2.1.2.2 Account creation process shall require a password

  * 1.2.1.2.3 Account creation process shall require a unique phone number or a unique email address

  * 1.2.1.2.4 Account creation process shall require the date of birth

* #### 1.2.1.3 Adding Information to a Account

  * 1.2.1.3.1 Accounts shall allow adding an email address to it if the account was created using only a phone number

  * 1.2.1.3.2 Accounts shall allow adding a phone number to it if the account was created using only an email address

  * 1.2.1.3.3 Accounts shall allow adding a first name to it

  * 1.2.1.3.4 Accounts shall allow adding a last name to it

  * 1.2.1.3.5 Accounts shall allow adding a profession to it

  * 1.2.1.3.6 Accounts shall allow adding a location to it

  * 1.2.1.3.7 Accounts shall allow updating the account as a doctor account via doctor verification

* #### 1.2.1.4 Editing the Information in an Account

  * 1.2.1.4.1 Accounts shall allow changing the email address in it

  * 1.2.1.4.2 Accounts shall allow changing the phone number in it

  * 1.2.1.4.3 Accounts shall allow changing the profile picture in it

  * 1.2.1.4.4 Accounts shall allow changing the first name in it

  * 1.2.1.4.5 Accounts shall allow changing the last name in it

  * 1.2.1.4.6 Accounts shall allow changing the profession in it

  * 1.2.1.4.7 Accounts shall allow changing the location in it

  * 1.2.1.4.8 Accounts shall allow resetting the password of that account

* #### 1.2.1.5 Removing Information from an Account

  * 1.2.1.5.1 Accounts shall allow removing the email address in it if there is a phone number in it

  * 1.2.1.5.2 Accounts shall allow removing the phone number in it if there is an email address in it

  * 1.2.1.5.3 Accounts shall allow removing the profile picture in it

  * 1.2.1.5.4 Accounts shall allow removing the first name in it

  * 1.2.1.5.5 Accounts shall allow removing the last name in it

  * 1.2.1.5.6 Accounts shall allow removing the profession in it

  * 1.2.1.5.7 Accounts shall allow removing the location in it

* #### 1.2.1.6 Deleting an Account

  * 1.2.1.6.1 Deleting process of an account shall require a confirmation from the user

  * 1.2.1.6.2 Deleting an account shall delete all data related to that account

* #### 1.2.1.7 Logging in/Logging out

  * 1.2.1.7.1 Accounts shall allow logging in by either the username, the phone number, or the email of that account

  * 1.2.1.7.2 Accounts shall not allow login after 5 failed attempts due to incorrect password

  * 1.2.1.7.3 Accounts shall allow staying logged in

### 1.2.2 Doctor verification

* 1.2.2.1 Doctor verification shall be achievable via either diploma tescil no or e-devlet bilgi bankası

* 1.2.2.2 Both doctor verification methods shall require a confirmation from an admin

* 1.2.2.3 The area of expertise of the doctor shall be matched with their account in the process of doctor verification (see 1.2.1.1.16)

### 1.2.3 Reputation System

* 1.2.3.1 New accounts shall have 0 reputation

* 1.2.3.2 Upvotes a user's posts and comments get shall increase their account's reputation

* 1.2.3.3 Downvotes a user's posts and comments get shall decrease their account's reputation

* 1.2.3.4 Users whose account has a negative reputation gets banned automatically by the system

### 1.2.4 Forum

* #### 1.2.4.1 Posts

  * ##### 1.2.4.1.1 Post Properties

    * 1.2.4.1.1.1 Posts shall have a title

    * 1.2.4.1.1.2 Posts shall have a description

    * 1.2.4.1.1.3 Posts shall have an author

    * 1.2.4.1.1.4 Posts shall have upvote counts

    * 1.2.4.1.1.5 Posts shall have downvote counts

    * 1.2.4.1.1.6 Posts shall have a comment section

    * 1.2.4.1.1.7 Posts shall have any number of labels

    * 1.2.4.1.1.8 Posts shall not have more than one field label

  * ##### 1.2.4.1.2 Creating a Post

    * 1.2.4.1.2.1 Post creation process shall require a title

    * 1.2.4.1.2.2 Post creation process shall require a description

    * 1.2.4.1.2.3 Post creation process should require a field label

    * 1.2.4.1.2.4 Post creation process shall allow adding any number of labels

    * 1.2.4.1.2.5 Post creation process shall allow adding media

    * 1.2.4.1.2.6 Post creation process shall allow marking the post as nsfw and blurring the attached media

    * 1.2.4.1.2.7 Post creation process shall allow mentioning users in the description

  * ##### 1.2.4.1.3 Editing a Post

    * 1.2.4.1.3.1 Post editing process shall allow changing the post's title

    * 1.2.4.1.3.2 Post editing process shall allow changing the post's description

    * 1.2.4.1.3.3 Post editing process shall allow changing the post's labels

    * 1.2.4.1.3.4 Post editing process shall allow removing any attached media

    * 1.2.4.1.3.5 Post editing process shall allow adding media

  * ##### 1.2.4.1.4 Deleting a Post

    * 1.2.4.1.4.1 Post deleting process shall allow deleting a post along with its comments

    * 1.2.4.1.4.2 Post deleting process shall require a confirmation from the user who is deleting the post

  * ##### 1.2.4.1.5 Viewing a Post

    * 1.2.4.1.5.1 Post view shall show the title of a post

    * 1.2.4.1.5.2 Post view shall show the description of a post

    * 1.2.4.1.5.3 Post view shall show the vote counts of a post

    * 1.2.4.1.5.4 Post view shall show a truncated list of comments

    * 1.2.4.1.5.5 Post view shall show a truncated list of labels

    * 1.2.4.1.5.6 Post view shall allow listing all of the comments of the post

    * 1.2.4.1.5.7 Post view shall allow listing all of the labels of the post

* #### 1.2.4.2 Labels

  * 1.2.4.2.1 Labels shall have a unique name

  * 1.2.4.2.2 Labels shall have a label type

  * 1.2.4.2.3 Content labels shall have an ontological connection to at least one of the field labels

  * 1.2.4.2.4 Label types shall have a unique and easily distinguishable color

  * 1.2.4.2.5 Admins shall be able to add a label to the system

  * 1.2.4.2.6 Admins shall be able to edit a label

  * 1.2.4.2.7 Admins shall be able to remove a label

* #### 1.2.4.3 Comments

  * ##### 1.2.4.3.1 Comment Properties

    * 1.2.4.3.1.1 Comments shall have a description

    * 1.2.4.3.1.2 Comments shall have an author

    * 1.2.4.3.1.3 Comments shall have upvote counts

    * 1.2.4.3.1.4 Comments shall have downvote counts

    * 1.2.4.3.1.5 Comments shall have a comment section

  * ##### 1.2.4.3.2 Creating a Comment

    * 1.2.4.3.2.1 Comments shall be created via posts

    * 1.2.4.3.2.2 Comment creation process shall require a description

    * 1.2.4.3.2.3 Comment creation process shall allow mentioning users in the description

  * ##### 1.2.4.3.3 Editing a Comment

    * 1.2.4.3.3.1 Comment editing process shall allow changing the description of a comment

  * ##### 1.2.4.3.4 Deleting a Comment

    * 1.2.4.3.4.1 Comment deleting process shall allow deleting a comment along with its comments

    * 1.2.4.3.4.2 Comment deleting process shall require a confirmation from the user who is deleting the comment

  * ##### 1.2.4.3.5 Viewing a Comment

    * 1.2.4.3.5.1 Comments shall be visible under the post they belong to

    * 1.2.4.3.5.2 Comments shall be truncated as default

    * 1.2.4.3.5.3 Comments shall be expandable to view its full description

* #### 1.2.4.4 Searchbar

  * ##### 1.2.4.4.1 Searchbar Properties

    * 1.2.4.4.1.1 Searchbar shall have a textbox accepting alphanumeric and special characters

    * 1.2.4.4.1.2 Searchbar shall have a search button

  * ##### 1.2.4.4.2 Suggestions

    * 1.2.4.4.2.1 Searchbar shall create a suggestion list, listing all searchables except strings, starting with the character sequence entered into the textbox

    * 1.2.4.4.2.2 Suggestion list shall filter out searchables as more characters are typed into the textbox

    * 1.2.4.4.2.3 Suggestion list shall have a row at the top containing filter switches for the names of the searchable classes.

    * 1.2.4.4.2.4 Flipping a switch other than the string switch shall filter out all other types of searchables from the suggestion list

    * 1.2.4.4.2.5 Flipping the string switch shall add the string typed into the textbox of the searchbar as a searchable to the search

    * 1.2.4.4.2.6 Selecting a searchable from the suggestion list shall add the selected searchable to the search

  * ##### 1.2.4.4.3 Searching

    * 1.2.4.4.3.1 Search results shall be a list of post previews of the relevant posts from most relevant to least relevant by default

    * 1.2.4.4.3.2 Search results shall be able to be reordered by time

    * 1.2.4.4.3.3 Search results shall be able to be reordered by vote counts

* #### 1.2.4.5 Post Preview

  * 1.2.4.5.1 Post preview shall act as a hyperlink to the post it belongs to

### 1.2.5 Chatbot

* 1.2.5.1 Chatbot shall have a set of questions that are predetermined in the system that the users can select to ask the chatbot.

* 1.2.5.2 The predetermined questions that the chatbot presents should be about how to use the app.

* 1.2.5.3 The chatbot shall have a set of predetermined follow-up questions that the users can select to get more detailed information about the topic or to ask about another topic.

* 1.2.5.4 Chatbot questions are semantically linked to each other in order to clarify the topic which the user is looking for.

* 1.2.5.5 Chatbot shall give information on the related topic depending on the questions selected by the user.

* 1.2.5.6 The information presented by the chatbot should contain information about the location or the functionality of a certain feature of the app.

### 1.2.6 Home Feed

* 1.2.6.1 Home feed shall be a list of post previews

* 1.2.6.2 Post previews that should be listed in an account's home feed shall consist of the trending posts grouped 10 by 10.

### 1.2.7 Messaging

* 1.2.7.1 Messaging interface shall allow text messages

* 1.2.7.2 Messaging interface shall allow media in the message

* 1.2.7.3 Messaging interface shall allow the user to block another user

* 1.2.7.4 Messaging interface shall allow the user to unblock another user

* 1.2.7.5 Messaging interface shall not carry a message from the sender to the receiver if the receiver blocked the sender

* 1.2.7.6 Messaging interface shall prompt the receiver if they want to receive a message from a user whom they have not received a message before

* 1.2.7.8 Messaging interface shall prevent any user from writing a message to a user who turned off the messaging feature (see 1.1.1.10)

### 1.2.8 Account Suspension

* 1.2.8.1 Banned users shall not be able to create posts

* 1.2.8.2 Banned users shall not be able to comment

* 1.2.8.3 Banned users shall not be able to message any user

### 1.2.9 Notifications

* 1.2.9.1 When a post is shared, 3 randomly picked doctor-type users from the group of doctors whose expertise match the content label of the post (see 1.2.2.3) and notifications are turned on (see 1.1.1.11) should be notified.

* 1.2.9.2 When a notification of a post is clicked by the user, it should take the user to the post preview of the post.

* 1.2.9.3 When the number of upvotes a post or comment gets surpasses a certain amount, its author shall be notified.

* 1.2.9.4 When a post gets a comment, its author shall be notified.

# 2 Non-Functional Requirements

## 2.1 Security

* 2.1.1 Two-factor authentication should be used for users who try to log in to their accounts.

* 2.1.2 The system shall regularly check for malware.

* 2.1.3 Interactions in the website shall use SSL technology.

* 2.1.4 The system shall use the HTTPS protocol.

* 2.1.5 Users' personal information should be hidden from other members.

## 2.2 Response

* 2.2.1 A request made to the server should be responded to in no more than 5 seconds.

## 2.3 Availability

* 2.3.1 The application shall be available as a native website via modern web browsers.

* 2.3.2 The application shall be available as a native mobile application on Android platforms.

* 2.3.3 The application shall be dockerized.

* 2.3.4 The application shall be deployable to a configurable server.

* 2.3.5 The application shall support the English characters.

## 2.4 Reliability

* 2.4.1 The system shall always run if not intentionally shut down.

* 2.4.2 The application shall be portable and have a dedicated server.

* 2.4.3 The server shall scale when needed.

## 2.5 Privacy

* 2.5.1 The system shall store the data securely.

* 2.5.2 The system shall provide a privacy policy to the users beforehand to inform what kind of data will be requested, how it will be stored, whom it will be shared.