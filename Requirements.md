# Table of Contents
* ## [Glossary](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#glossary-1)
* ## [1 Functional Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#1-functional-requirements-1)
  * ### [1.1 User Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#11-user-requirements-1)
    * [1.1.1 Account Management](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#111-account-management)
    * [1.1.2 Interactions Between The Users and Forum](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#112-interactions-between-the-users-and-forum)
    * [1.1.3 Interactions Between The Users](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#113-interactions-between-the-users)
    * [1.1.4 Interactions Between The Users and the Chatbot](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#114-interactions-between-the-users-and-the-chatbot)
  * ### [1.2 System Requirements](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#12-system-requirements-1)
    * [1.2.1 Reputation System](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#121-reputation-system)
    * [1.2.2 Forum](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#122-forum)
    * [1.2.3 Chatbot](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#123-chatbot)
    * [1.2.4 Home Feed](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#124-home-feed)
    * [1.2.5 Notifications](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#125-notifications)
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

- **_label type_**: Post-type, field or content.

- **_content labels_**: Any medical label that may be relevant to the content of a post and not a field label (i.e. diseases, symptoms), for example, DBpedia or any other ontology.

- **_field label_**: Labels for medical fields.

- **_post-type labels_**: Information, experience, advice, question.

- **_post preview_**: A card containing the title, upvote & comment counts, and brief of a post.

- **_registered user_**: Any user who created an account.

- **_doctor_**: Any registered user who has verified that they are a doctor.

- **_searchable_**: Usernames, content labels, field labels, post type labels, strings, location.

- **_suggestion list_**: A scrollable dropdown list of searchables.

- **_user_**: Any type of user.

# 1 Functional Requirements

## 1.1 User Requirements

### 1.1.1 Account Management

* #### 1.1.1.1 Creating an Account

  * 1.1.1.1.1 Unregistered users shall be able to create an account by providing a unique username, a password, a unique email address or a unique phone number, and their birth date.

* #### 1.1.1.2 Adding Information to a Account

  * 1.1.1.2.1 Registered users shall be able to add an email address to their account if the account was created using only a phone number.

  * 1.1.1.2.2 Registered users shall be able to add a phone number to their account if the account was created using only an email address.

  * 1.1.1.2.3 Registered users shall be able to add their first name to their account.

  * 1.1.1.2.4 Registered users shall be able to add a last name to their account.

  * 1.1.1.2.5 Registered users shall be able to add a profession to their account.

  * 1.1.1.2.6 Registered users shall be able to add a location to their account.

  * 1.1.1.2.7 Registered users shall be able to update their account as a doctor account via [doctor verification](https://github.com/bounswe/bounswe2022group6/wiki/D2:-Requirements#1117-doctor-verification).

* #### 1.1.1.3 Editing the Information in an Account

  * 1.1.1.3.1 Registered users shall be able to change the email address in their accounts.

  * 1.1.1.3.2 Registered users shall be able to change the phone number in their account.

  * 1.1.1.3.3 Registered users shall be able to change the profile picture in their account.

  * 1.1.1.3.4 Registered users shall be able to change the first name in their account.

  * 1.1.1.3.5 Registered users shall be able to change the last name in their account.

  * 1.1.1.3.6 Registered users shall be able to change the profession in their account.

  * 1.1.1.3.7 Registered users shall be able to change the location of their accounts.

  * 1.1.1.3.8 Registered users shall be able to change the password of their accounts.
  
  * 1.1.1.3.9 Registered users shall be able to turn off the messaging feature in order not to receive any messages.

  * 1.1.1.3.10 Registered users shall be able to turn off the notifications feature in order not to receive any notifications related to posts.  

  * 1.1.1.3.11 Registered users shall be able to turn on the notifications feature in order to receive notifications related to posts.

  * 1.1.1.3.12 Registered users shall be able to turn off the messaging feature in order not to receive messages.

  * 1.1.1.3.13 Registered users shall be able to turn on the messaging feature in order to receive messages.

* #### 1.1.1.4 Removing Information from an Account

  * 1.1.1.4.1 Registered users shall be able to remove the email address from their account if there is a phone number in it.

  * 1.1.1.4.2 Registered users shall be able to remove the phone number from their account if there is an email address in it.

  * 1.1.1.4.3 Registered users shall be able to remove the profile picture from their account.

  * 1.1.1.4.4 Registered users shall be able to remove the first name from their account.

  * 1.1.1.4.5 Registered users shall be able to remove the last name from their account.

  * 1.1.1.4.6 Registered users shall be able to remove the profession from their account.

  * 1.1.1.4.7 Registered users shall be able to remove the location from their accounts.

  * 1.1.1.4.8 Users shall confirm their request when removing any information from an account.

* #### 1.1.1.5 Deleting an Account

  * 1.1.1.5.1 Registered users shall be able to delete their accounts.
  
  * 1.1.1.5.2 Admins shall be able to delete any account.

  * 1.1.1.5.3 Users shall confirm their request when deleting an account.

* #### 1.1.1.6 Logging in/Logging out

  * 1.1.1.6.1 Registered users shall be able to log in by providing their password with either the username, phone number, or email of their account.

  * 1.1.1.6.2 Registered users shall not be able to log in after 5 failed attempts due to incorrect passwords.

  * 1.1.1.6.3 Registered users shall be able to stay logged in.

  * 1.1.1.6.4 Registered users shall be able to log out from the application. 

* #### 1.1.1.7 Doctor verification

  * 1.1.1.7.1 Registered users shall be able to verify that they are doctors via either "diploma tescil no" or "e-devlet bilgi bankası".

  * 1.1.1.7.2 Admins shall be able to verify that a user who provided the information in 1.1.1.7.1 is a doctor.

  * 1.1.1.7.3 Admins shall determine the area of expertise of a doctor with the information in 1.1.1.7.1.

  * 1.1.1.7.4 Admins shall determine the graduation year of a doctor with the information in 1.1.1.7.1.

  * 1.1.1.7.5 Admins shall determine the graduation place of a doctor with the information in 1.1.1.7.1.

### 1.1.2 Interactions Between The Users and Forum

* #### 1.1.2.1 Interactions Between the Users and the Searchbar/Search Results

  * 1.1.2.1.1 Users shall be able to search for any number of searchables.

  * 1.1.2.1.2 Users shall be able to filter the suggested searchables.

  * 1.1.2.1.3 Users shall be able to sort the search results by time.

  * 1.1.2.1.4 Users shall be able to sort the search results by vote count.

* #### 1.1.2.2 Interactions Between the Users and the Posts

  * ##### 1.1.2.2.1 Creating a Post

    * 1.1.2.2.1.1 Registered users shall provide a title when creating a post.

    * 1.1.2.2.1.2 Registered users shall provide a description when creating a post.
  
    * 1.1.2.2.1.3 Registered users shall provide a post-type label when creating a post.

    * 1.1.2.2.1.4 Registered users shall be able to add any number of labels to their posts.
  
    * 1.1.2.2.1.5 Registered users shall be able to add media to their posts.
	
    * 1.1.2.2.1.6 Registered users shall be able to mark their posts as NSFW and blur the attached media.

    * 1.1.2.2.1.7 Registered users shall be able to mention other registered users in the description of their posts.

  * ##### 1.1.2.2.2 Editing a Post
  
    * 1.1.2.2.2.1 Registered users shall be able to change their posts' titles.

    * 1.1.2.2.2.2 Registered users shall be able to change their posts' descriptions.
	
    * 1.1.2.2.2.3 Registered users shall be able to change their posts' labels.
	
    * 1.1.2.2.2.4 Registered users shall be able to remove media from their posts.
	
    * 1.1.2.2.2.5 Registered users shall be able to add media to their posts.

    * 1.1.2.2.2.6 Registered users shall be able to mark / unmark their posts as NSFW and blur / unblur the attached media.

    * 1.1.2.2.2.7 Registered users shall be able to mention / unmention other registered users in the description of their posts.



  * ##### 1.1.2.2.3 Deleting a Post
  
    * 1.1.2.2.3.1 Registered users shall be able to delete their posts along with their comments.
	
    * 1.1.2.2.3.2 Admins shall be able to delete any post along with its comments.
	
    * 1.1.2.2.3.3 Users who are deleting a post shall confirm their request.

  * ##### 1.1.2.2.4 Viewing a Post

    * 1.1.2.2.4.1 Users shall be able to view the title of a post.

    * 1.1.2.2.4.2 Users shall be able to view the description of a post.

    * 1.1.2.2.4.3 Users shall be able to view the vote counts of a post.

    * 1.1.2.2.4.4 Users shall be able to view a truncated list of comments.

    * 1.1.2.2.4.5 Users shall be able to view a truncated list of labels.

    * 1.1.2.2.4.6 Users shall be able to expand the list of comments on a post.

    * 1.1.2.2.4.7 Users shall be able to expand the list of labels of a post.

    * 1.1.2.2.4.8 Users shall be able to view the media attached to a post.

    * 1.1.2.2.4.9 Users shall be able to view the post date and time of a post.
	
  * ##### 1.1.2.2.5 Voting a Post
  
    * 1.1.2.2.5.1 Registered users shall be able to upvote posts.
	
    * 1.1.2.2.5.2 Registered users shall be able to downvote posts.
	
    * 1.1.2.2.5.3 Registered users shall be able to unvote posts.
	
* #### 1.1.2.3 Interactions Between the Users and the Comments

  * ##### 1.1.2.3.1 Creating a Comment
  
    * 1.1.2.3.1.1 Registered users shall be able to comment under a post.
    
    * 1.1.2.3.1.2 Registered users shall be able to comment under a comment.
	
    * 1.1.2.3.1.3 Registered users shall be able to add media to their comments.
	
    * 1.1.2.3.1.4 Registered users shall be able to mark their comments as NSFW and blur the media attached to them.
  
    * 1.1.2.3.1.5 Registered users shall be able to mention other registered users in their comments.
	
  * ##### 1.1.2.3.2 Editing a Comment
  
    * 1.1.2.3.2.1 Registered users shall be able to edit their comments' descriptions.
	
    * 1.1.2.3.2.2 Registered users shall be able to add media to their comments.
	
    * 1.1.2.3.2.3 Registered users shall be able to remove media from their comments.
  
  * ##### 1.1.2.3.3 Deleting a Comment
  
    * 1.1.2.3.3.1 Registered users shall be able to delete their comments along with their comments.
	
    * 1.1.2.3.3.2 Admins shall be able to delete any comment along with its comments.
	
    * 1.1.2.3.3.3 Users who delete a comment shall confirm their request.

  * ##### 1.1.2.3.4 Viewing a Comment

    * 1.1.2.3.4.1 Users shall be able to view the title of a comment.

    * 1.1.2.3.4.2 Users shall be able to view the description of a comment.

    * 1.1.2.3.4.3 Users shall be able to view the vote counts of a comment.

    * 1.1.2.3.4.4 Users shall be able to view a truncated list of comments.

    * 1.1.2.3.4.6 Users shall be able to expand the list of comments on a comment.

  * ##### 1.1.2.3.5 Voting a Comment
  
    * 1.1.2.3.5.1 Registered users shall be able to upvote comments.
	
    * 1.1.2.3.5.2 Registered users shall be able to downvote comments.
	
    * 1.1.2.3.5.3 Registered users shall be able to unvote comments.
	
* #### 1.1.2.4 Label Management
  
  * 1.1.2.4.1 Admins shall be able to add a label to the system.

  * 1.1.2.4.2 Admins shall be able to edit a label.

  * 1.1.2.4.3 Admins shall be able to remove a label.

### 1.1.3 Interactions Between The Users

* #### 1.1.3.1 Messaging

  * 1.1.3.1.1 Registered users shall be able to send text messages to each other.
  
  * 1.1.3.1.2 Registered users shall be able to send media messages to each other.

  * 1.1.3.1.3 Registered users shall be able to choose if they want to see the message sent to them.

  * 1.1.3.1.4 Registered users shall be able to block another user.
  
  * 1.1.3.1.5 Registered users shall be able to unblock a user that they blocked.
  
  * 1.1.3.1.6 Registered users shall not be able to send a message to a user who blocked them.
  
  * 1.1.3.1.7 Registered users shall not be able to send a message to a user who turned off their messaging feature.
  
  * 1.1.3.1.8 Registered users shall receive a prompt asking them if they want to receive the message sent if the sender is a user whom they have not messaged before.

* #### 1.1.3.2 Reporting

  * 1.1.3.2.1 Registered users shall be able to report other registered users for spam.

  * 1.1.3.2.2 Registered users shall be able to report other registered users for harassment.

  * 1.1.3.2.3 Registered users shall be able to report posts or comments for misinformation.

  * 1.1.3.2.4 Registered users shall be able to report posts or comments for content violating the app rules.

  * 1.1.3.2.5 Registered users shall be able to report posts or comments for content mislabeling.

  * 1.1.3.2.6 Admins shall be able to list reported posts along with their reason for reporting.

### 1.1.4 Interactions Between The Users and the Chatbot

* 1.1.4.1 Users shall be able to ask predetermined questions to the chatbot.

* 1.1.4.2 Users shall be able to choose a predetermined answer to the follow-up questions of the chatbot.

* 1.1.4.3 Users shall be able to acquire information from the chatbot depending on their answers to the questions asked by the chatbot.

## 1.2 System Requirements

### 1.2.1 Reputation System

* 1.2.1.1 New accounts shall have 0 reputations.

* 1.2.1.2 Upvotes a user's posts and comments get shall increase their account's reputation.

* 1.2.1.3 Downvotes a user's posts and comments get shall decrease their account's reputation.

* 1.2.1.4 Accounts with a certain amount of negative reputation shall be deleted by the system automatically

### 1.2.2 Forum

* #### 1.2.2.1 Labels

  * 1.2.2.1.1 All labels shall have a unique name.

  * 1.2.2.1.2 There shall be 3 different label types as follows: post-type label, field label, and content label, as explained in [Glossary](https://github.com/bounswe/bounswe2022group6/wiki/Requirements#glossary-1).

  * 1.2.2.1.3 All content labels shall be connected to at least one of the field labels in an ontological manner.

  * 1.2.2.1.4 Label types shall have a unique and easily distinguishable color.

* #### 1.2.2.2 Searchbar

  * ##### 1.2.2.2.1 Suggestion List

    * 1.2.2.2.1.1 Searchbar shall create a suggestion list, listing all searchables except strings, starting with the character sequence entered into the textbox.

    * 1.2.2.2.1.2 Suggestion list shall filter out searchables as more characters are typed into the textbox.

    * 1.2.2.2.1.3 Suggestion list shall have a row at the top containing filter switches for the names of the searchable classes.

    * 1.2.2.2.1.4 Flipping a switch other than the string switch shall filter out all other types of searchables from the suggestion list.

    * 1.2.2.2.1.5 Flipping the string switch shall add the string typed into the textbox of the search bar as a searchable to the search.

    * 1.2.2.2.1.6 Selecting a searchable from the suggestion list shall add the selected searchable to the search.

  * ##### 1.2.2.2.2 Searching

    * 1.2.2.2.2.1 Search results shall be a list of post previews of the posts having the searchables that the search is done by.

    * 1.2.2.2.2.2 Search results shall be sorted by most upvoted in the last month by default.

* #### 1.2.2.3 Post Previews

  * 1.2.2.3.1 A post preview shall consist of the title, #upvote, #comments, and the first 75 characters of the post as a brief.
  * 1.2.2.3.2 A post preview shall act as a hyperlink to the post that it belongs to.

### 1.2.3 Chatbot

* 1.2.3.1 Chatbot shall have a set of questions that are predetermined in the system that the users can select to ask the chatbot.

* 1.2.3.2 The predetermined questions that the chatbot presents shall include how to use the app.

* 1.2.3.3 The chatbot shall have a set of predetermined follow-up questions that the users can select to get more detailed information about the topic or to ask about another topic.

* 1.2.3.4 Chatbot questions shall be semantically linked to each other to clarify the topic which the user is looking for.

* 1.2.3.5 Chatbot shall give information on the related topic depending on the questions selected by the user.

* 1.2.3.6 The replies generated by the chatbot should contain information about where to find and the functionality of a certain feature of the app.

### 1.2.4 Home Feed

* 1.2.4.1 Every account shall have a home feed.

* 1.2.4.2 Home feed shall be a list of post previews.

* 1.2.4.3 Post previews shall be listed in an account's HomeFeed in the order of the most upvote in the last 30 days.

* 1.2.4.4 HomeFeed shall consist of 50 post previews, grouped 10 by 10 on pages with indexes 1-5.

### 1.2.5 Notifications

* 1.2.5.1 When a post is shared, 3 randomly picked doctor-type users from the group of doctors whose expertise matches the content label of the post (see 1.1.1.7.3) and notifications are turned on (see 1.1.1.3.11) shall be notified.

* 1.2.5.2 When a notification of a post is clicked by the user, it shall take the user to the post.

* 1.2.5.3 When the number of upvotes or downvotes surpasses any power of 10 (10, 100, 1000, etc.), its author shall be notified.

* 1.2.5.4 When a post gets a comment, its author shall be notified.

* 1.2.5.5 When a user gets a message, the user shall be notified.

# 2 Non-Functional Requirements

## 2.1 Security

* 2.1.1 Two-factor authentication should be used for users who try to log in to their accounts.

* 2.1.2 The system shall regularly check for malware.

* 2.1.3 Interactions on the website shall use SSL technology.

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

* 2.5.2 The system shall provide a privacy policy to the users beforehand to inform them what kind of data will be requested, how it will be stored, and with whom it will be shared.