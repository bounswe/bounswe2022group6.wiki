# Table of Contents
* [Glossary](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#glossary)
* [1 User Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#1-user-requirements)
  * [1.1 Account Management](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#11-account-management)
  * [1.2 Interactions Between The Users and Forum](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#12-interactions-between-the-users-and-forum)
  * [1.3 Interactions Between The Users](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#13-interactions-between-the-users)
  * [1.4 Interactions Between The Users and the Chatbot](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#14-interactions-between-the-users-and-the-chatbot)
* [2 System Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#2-system-requirements)
  * [2.1 Accounts](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#21-accounts)
  * [2.2 Doctor vericfication](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#22-doctor-vericfication)
  * [2.3 Reputation System](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#23-reputation-system)
  * [2.4 Forum](https://github.com/bounswe/bounswe2022group6/wiki/Requirementsw#24-forum)
  * [2.5 Chatbot](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#25-chatbot)
  * [2.6 Home Feed](https://github.com/bounswe/bounswe2022group6/wiki/Requirementsw#26-home-feed)
  * [2.7 Messaging](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#27-messaging)

# Glossary

_admin_: any user user who monitors and moderates the content on the app

_author_: the user who is the creator of a post

_comment section_: the section of a post/comment where the comments on that post/comment are located

_content labels_: any medical label that may be relevant to the content of a post and not a field label (i.e. diseases, symptoms) (DBpedia or any other ontology)

_doctor_: any registered user who verified that they are a doctor

_field label_: labels for medical fields

_label type_: post-type, field or content

_post preview_: a card containing the title, upvote & comment counts and a brief of the post it belongs to

_post-type labels_: information, experience, advice, question

_registered user_: any user who created an account

_searchable_: usernames, content labels, field label, post type labels, strings, location

_suggestion list_: a scrollable dropdown list of searchables

_user_: any type of user

# 1 User Requirements

## 1.1 Account Management

* 1.1.1 Unregistered users shall be able to create an account

* 1.1.2 Registered users shall be able to add information to their account

* 1.1.3 Registered users shall be able to change the information on their account

* 1.1.4 Registered users shall be able to remove information from their accounts

* 1.1.5 Registered users shall be able to verify that they are a doctor

* 1.1.6 Registered users shall be able to log in to their account

* 1.1.7 Registered users shall be able to log out of their account

* 1.1.8 Registered users shall be able to delete their account

* 1.1.9 Admins shall be able to delete an account

## 1.2 Interactions Between The Users and Forum

### 1.2.1 Interactions Between the Users and the Searchbar

* 1.2.1.1 Users shall be able to search for any number searchables

* 1.2.1.2 Users shall be able to filter the suggested searchables

### 1.2.2 Interactions Between the Users and the Posts

* 1.2.2.1 Registered users shall be able to create posts

* 1.2.2.2 Registered users shall be able to edit their posts

* 1.2.2.3 Registered users shall be able to delete their posts

* 1.2.2.4 Admins shall be able to delete a post

* 1.2.2.5 Users shall be able to view a post

* 1.2.2.6 Registered users shall be able to comment on a post

* 1.2.2.7 Registered users shall be able to edit their comments

* 1.2.2.8 Registered users shall be able to delete their comments

* 1.2.2.9 Admins shall be able to delete a comment

* 1.2.2.10 Registered users and admins shall be able to upvote posts

* 1.2.2.11 Registered users and admins shall be able to downvote posts

* 1.2.2.12 Registered users and admins shall be able to remove their votes from a post

* 1.2.2.13 Registered users and admins shall be able to upvote comments

* 1.2.2.14 Registered users and admins shall be able to downvote comments

* 1.2.2.15 Registered users and admins shall be able to remove their votes from a comment

## 1.3 Interactions Between The Users

### 1.3.1 Banning/Unbanning

* 1.3.1.1 Admins shall be able to ban a registered user for a duration of their choosing

* 1.3.1.2 Admins shall be able to unban a registered user

### 1.3.2 Messaging

* 1.3.2.1 Registered users shall be able to send messages to each other

* 1.3.2.2 Registered users shall be able to choose if they want to see the message sent to them

* 1.3.2.3 Registered users shall be able to block another user

## 1.4 Interactions Between The Users and the Chatbot

* 1.4.1 Users shall be able to ask predetermined questions to the chatbot

* 1.4.2 Users shall be able to choose a predetermined answer to the followup questions of the chatbot

# 2 System Requirements

## 2.1 Accounts

### 2.1.1 Properties

* 2.1.1.1 Accounts shall have a unique username

* 2.1.1.2 Accounts shall have a password

* 2.1.1.3 Accounts shall have a unique email address if they have one

* 2.1.1.4 Accounts shall have a unique phone number if they have one

* 2.1.1.5 Accounts shall have an optional first name field

* 2.1.1.6 Accounts shall have an optional last name field

* 2.1.1.7 Accounts shall have an optional location field

* 2.1.1.8 Accounts shall have an optional profession field

* 2.1.1.9 Accounts shall have an optional profile picture

* 2.1.1.10 Accounts shall have reputation points

* 2.1.1.11 Accounts shall be deletable by their owner or an admin

* 2.1.1.12 Accounts shall be suspendable by an admin

* 2.1.1.13 Any data related to an account shall be deleted after an account is deleted

* 2.1.1.14 Accounts shall have a history that keeps track of the posts visited by the owner of that account

* 2.1.1.15 Accounts shall have a home feed

### 2.1.2 Creating an Account

* 2.1.2.1 Account creation process shall require a unique username

* 2.1.2.2 Account creation process shall require a password

* 2.1.2.3 Account creation process shall require a unique phone number or a unique email address

* 2.1.2.4 Account creation process shall require the date of birth

### 2.1.3 Adding Information to a Account

* 2.1.3.1 Accounts shall allow adding an email address to it if the account was created using only a phone number

* 2.1.3.2 Accounts shall allow adding a phone number to it if the account was created using only an email address

* 2.1.3.3 Accounts shall allow adding a first name to it

* 2.1.3.4 Accounts shall allow adding a last name to it

* 2.1.3.5 Accounts shall allow adding a profession to it

* 2.1.3.6 Accounts shall allow adding a location to it

* 2.1.3.7 Accounts shall allow updating the account as a doctor account via doctor verification

### 2.1.4 Editing the Information in an Account

* 2.1.4.1 Accounts shall allow changing the email addres in it

* 2.1.4.2 Accounts shall allow changing the phone number in it

* 2.1.4.3 Accounts shall allow changing the profile picture in it

* 2.1.4.4 Accounts shall allow changing the first name in it

* 2.1.4.5 Accounts shall allow changing the last name in it

* 2.1.4.6 Accounts shall allow changing the profession in it

* 2.1.4.7 Accounts shall allow changing the location in it

* 2.1.4.8 Accounts shall allow resetting the password of that account

### 2.1.5 Removing Information from an Account

* 2.1.5.1 Accounts shall allow removing the email address in it if there is a phone number in it

* 2.1.5.2 Accounts shall allow removing the phone number in it if there is an email address in it

* 2.1.5.3 Accounts shall allow removing the profile picture in it

* 2.1.5.4 Accounts shall allow removing the first name in it

* 2.1.5.5 Accounts shall allow removing the last name in it

* 2.1.5.6 Accounts shall allow removing the profession in it

* 2.1.5.7 Accounts shall allow removing the location in it

### 2.1.6 Deleting an Account

* 2.1.6.1 Deleting process of an account shall require a confirmation from the user

* 2.1.6.2 Deleting an account shall delete all data related to that account

### 2.1.7 Logging in/Logging out

* 2.1.7.1 Accounts shall allow logging in by either the username, the phone number, or the email of that account

* 2.1.7.2 Accounts shall not allow login after 5 failed attempts due to incorrect password

* 2.1.7.3 Accounts should allow staying logged in

## 2.2 Doctor vericfication

* 2.2.1 Doctor verification shall be achievable via either diploma tescil no or e-devlet bilgi bankası

* 2.2.2 Both doctor verification methods shall require a confirmation from an admin

## 2.3 Reputation System

* 2.3.1 New accounts shall have 0 reputation

* 2.3.2 Upvotes a user's posts and comments get shall increase their account's reputation

* 2.3.3 Downvotes a user's posts and comments get shall decrease their account's reputation

* 2.3.4 Users whose account has a negative reputation gets banned automatically by the system

## 2.4 Forum

### 2.4.1 Posts

#### 2.4.1.1 Properties

* 2.4.1.1.1 Posts shall have a title

* 2.4.1.1.2 Posts shall have a description

* 2.4.1.1.3 Posts shall have an author

* 2.4.1.1.4 Posts shall have upvote counts

* 2.4.1.1.5 Posts shall have downvote counts

* 2.4.1.1.6 Posts shall have a comment section

* 2.4.1.1.7 Posts shall have any number of labels

* 2.4.1.1.8 Posts shall not have more than one field label

#### 2.4.1.2 Creating a Post

* 2.4.1.2.1 Post creation process shall require a title

* 2.4.1.2.2 Post creation process shall require a description

* 2.4.1.2.3 Post creation process should require a field label

* 2.4.1.2.4 Post creation process shall allow adding any number of labels

* 2.4.1.2.5 Post creation process shall allow adding media

* 2.4.1.2.6 Post creation process shall allow marking the post as nsfw and blurring the attached media

* 2.4.1.2.7 Post creation process shall allow mentioning users in the description

#### 2.4.1.3 Editing a Post

* 2.4.1.3.1 Post editing process shall allow changing the post's title

* 2.4.1.3.2 Post editing process shall allow changing the post's description

* 2.4.1.3.3 Post editing process shall allow changing the post's labels

* 2.4.1.3.4 Post editing process shall allow removing any attached media

* 2.4.1.3.5 Post editing process shall allow adding media

#### 2.4.1.4 Deleting a Post

* 2.4.1.4.1 Post deleting process shall allow deleting a post along with its comments

* 2.4.1.4.2 Post deleting process shall require a confirmation from the user who is deleting the post

#### 2.4.1.5 Viewing a Post

* 2.4.1.5.1 Post view shall show the title of a post

* 2.4.1.5.2 Post view shall show the description of a post

* 2.4.1.5.3 Post view shall show the vote counts of a post

* 2.4.1.5.4 Post view shall show a truncated list of comments

* 2.4.1.5.5 Post view shall show a truncated list of labels

* 2.4.1.5.6 Post view shall allow listing all of the comments of the post

* 2.4.1.5.7 Post view shall allow listing all of the labels of the post

### 2.4.2 Labels

* 2.4.2.1 Labels shall have a unique name

* 2.4.2.2 Labels shall have a label type

* 2.4.2.3 Content labels shall have an ontological connection to at least one of the field labels

* 2.4.2.4 Label types shall have a unique and easily distinguishable color

* 2.4.2.5 Admins shall be able to add a label to the system

* 2.4.2.6 Admins shall be able to edit a label

* 2.4.2.7 Admins shall be able to remove a label

### 2.4.3 Comments

#### 2.4.3.1 Properties

* 2.4.3.1.1 Comments shall have a description

* 2.4.3.1.2 Comments shall have an author

* 2.4.3.1.3 Comments shall have upvote counts

* 2.4.3.1.4 Comments shall have downvote counts

* 2.4.3.1.5 Comments shall have a comment section

#### 2.4.3.2 Creating a Comment

* 2.4.3.2.1 Comments shall be created via posts

* 2.4.3.2.2 Comment creation process shall require a description

* 2.4.3.2.3 Comment creation process shall allow mentioning users in the description

#### 2.4.3.3 Editing a Comment

* 2.4.3.3.1 Comment editing process shall allow changing the description of a comment

#### 2.4.3.4 Deleting a Comment

* 2.4.3.4.1 Comment deleting process shall allow deleting a comment along with its comments

* 2.4.3.4.2 Comment deleting process shall require confirmation from the user who is deleting the comment

#### 2.4.3.5 Viewing a Comment

* 2.4.3.5.1 Comments shall be visible under the post they belong to

* 2.4.3.5.2 Comments shall be truncated as default

* 2.4.3.5.3 Comments shall be expandable to view its full description

### 2.4.4 Searchbar

#### 2.4.4.1 Properties

* 2.4.4.1.1 Searchbar shall have a textbox accepting alphanumeric and special characters

* 2.4.4.1.2 Searchbar shall have a search button

#### 2.4.4.2 Suggestions

* 2.4.4.2.1 Searchbar shall create a suggestion list, listing all searchables except strings, starting with the character sequence entered to the textbox

* 2.4.4.2.2 Suggestion list shall filter out searchables as more characters are typed into the textbox

* 2.4.4.2.3 Suggestion list shall have a row at the top containing filter switches for the names of the searchable classes.

* 2.4.4.2.4 Flipping a switch other than the string switch shall filter out all other types of searchables from the suggestion list

* 2.4.4.2.5 Flipping the string switch shall add the string typed into the textbox of the searchbar as a searchable to the search

* 2.4.4.2.6 Selecting a searchable from the suggestion list shall add the selected searchable to the search

#### 2.4.4.3 Searching

* 2.4.4.3.1 Search results shall be a list of post previews of the relevant posts from most relevant to least relevant by default

* 2.4.4.3.2 Search results shall be able to be reordered by time

* 2.4.4.3.3 Search results shall be able to be reordered by vote counts

### 2.4.5 Post Preview

* 2.4.5.1 Post preview shall act as a hyperlink to the post it belongs to

## 2.5 Chatbot

* 2.5.1 Chatbot shall have a set of questions that are semantically linked to each other

* 2.5.2 Chatbot shall have a set of answers that the user can select for each question

* 2.5.3 Chatbot shall give information depending on the answers to the questions asked to the user

## 2.6 Home Feed

* 2.6.1 Home feed shall be a list of post previews

* 2.6.2 Post previews that should be listed in an account's home feed should be determined using the history of that account (_see: 2.1.1.14_)

## 2.7 Messaging