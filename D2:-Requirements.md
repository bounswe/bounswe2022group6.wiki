# Requirements

## Glossary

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

  * 1.1.1.1.1 Unregistered users shall provide a unique username when creating an account.

  * 1.1.1.1.2 Unregistered users shall provide a password when creating an account.

  * 1.1.1.1.3 Unregistered users shall provide a unique phone number or a unique email address when creating an account.

  * 1.1.1.1.4 Unregistered users shall provide their date of birth when creating an account.

* #### 1.1.1.2 Adding Information to a Account

  * 1.1.1.2.1 Registered users shall be able to add an email address to their account if the account was created using only a phone number.

  * 1.1.1.2.2 Registered users shall be able to add a phone number to their account if the account was created using only an email address.

  * 1.1.1.2.3 Registered users shall be able to add their first name to their account.

  * 1.1.1.2.4 Registered users shall be able to add a last name to their account.

  * 1.1.1.2.5 Registered users shall be able to add a profession to their account.

  * 1.1.1.2.6 Registered users shall be able to add a location to their account.

  * 1.1.1.2.7 Registered users shall be able to update their account as a doctor account via doctor verification. (see 1.1.1.7)

* #### 1.1.1.3 Editing the Information in an Account

  * 1.1.1.3.1 Registered users shall be able to change the email address in their account.

  * 1.1.1.3.2 Registered users shall be able to change the phone number in their account.

  * 1.1.1.3.3 Registered users shall be able to change the profile picture in their account.

  * 1.1.1.3.4 Registered users shall be able to change the first name in their account.

  * 1.1.1.3.5 Registered users shall be able to change the last name in their account.

  * 1.1.1.3.6 Registered users shall be able to change the profession in their account.

  * 1.1.1.3.7 Registered users shall be able to change the location of their account.

  * 1.1.1.3.8 Registered users shall be able to change the password of their account.
  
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

  * 1.1.1.4.7 Registered users shall be able to remove the location from their account.

* #### 1.1.1.5 Deleting an Account

  * 1.1.1.5.1 Registered users shall be able to delete their accounts.
  
  * 1.1.1.5.2 Admins shall be able to delete any account.

  * 1.1.1.5.3 Users shall confirm their request when deleting an account.

* #### 1.1.1.6 Logging in/Logging out

  * 1.1.1.6.1 Registered users shall be able to log in by providing their password with either the username, phone number, or the email of their account.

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
  
    * 1.1.2.2.1.3 Registered users shall provide a post type label when creating a post.

    * 1.1.2.2.1.4 Registered users shall be able to add any number of labels to their posts.
  
    * 1.1.2.2.1.5 Registered users shall be able to add media to their posts.
	
    * 1.1.2.2.1.6 Registered users shall be able to mark their posts as NSFW and blur the attached media.

    * 1.1.2.2.1.7 Registered users shall be able to mention other registered users in the description of their post.

  * ##### 1.1.2.2.2 Editing a Post
  
    * 1.1.2.2.2.1 Registered users shall be able to change their posts' title.

    * 1.1.2.2.2.2 Registered users shall be able to change their posts' descriptions.
	
    * 1.1.2.2.2.3 Registered users shall be able to change their posts' labels.
	
    * 1.1.2.2.2.4 Registered users shall be able to remove media from their posts.
	
    * 1.1.2.2.2.5 Registered users shall be able to add media to their posts.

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
  
    * 1.1.2.3.2.1 Registered users shall be able to edit their comments' description.
	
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
  
  * 1.1.3.1.8 Registered users shall receive a prompt asking them if they want to receive the message sent if the sender is a user whom they have not messaged with before.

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

* 1.2.1.1 New accounts shall have 0 reputation.

* 1.2.1.2 Upvotes a user's posts and comments get shall increase their account's reputation.

* 1.2.1.3 Downvotes a user's posts and comments get shall decrease their account's reputation.

* 1.2.1.4 Accounts with a certain amount of negative reputation shall be deleted by the system automatically

### 1.2.2 Forum

* #### 1.2.2.1 Labels

  * 1.2.2.1.1 Labels shall have a unique name.

  * 1.2.2.1.2 Labels shall have a label type.

  * 1.2.2.1.3 Content labels shall have an ontological connection to at least one of the field labels.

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

  * 1.2.2.3.1 Post preview shall act as a hyperlink to the post that it belongs to.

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

* 1.2.4.4 HomeFeed shall consist of 50 post previews, grouped 10 by 10 in pages with indexes 1-5.

### 1.2.5 Notifications

* 1.2.5.1 When a post is shared, 3 randomly picked doctor-type users from the group of doctors whose expertise matches the content label of the post (see 1.1.1.7.3) and notifications are turned on (see 1.1.1.3.11) should be notified.

* 1.2.5.2 When a notification of a post is clicked by the user, it should take the user to the post.

* 1.2.5.3 When the number of upvotes or downvotes surpasses a certain amount, its author shall be notified.

* 1.2.5.4 When a post gets a comment, its author shall be notified.

* 1.2.5.5 When a user gets a message, the user shall be notified.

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

* 2.5.2 The system shall provide a privacy policy to the users beforehand to inform what kind of data will be requested, how it will be stored, and with whom it will be shared.

# Scenarios & Mockups

## Scenario #1

### Melisa Dönmez

<img src="https://user-images.githubusercontent.com/74210334/159339384-83104a53-6f63-44cc-b982-a8f6a1de5192.png"  width="250" height="250" />

## Persona

* Age: 32 
* Job: Accountant
* Interest: sketching , solving sudoku, dancing 

## Story 

* She hates spending a lot of time in traffic. That’s why, she bought a new model motorcycle, and she prefers using it over her old car. While driving to work, she had an unlucky traffic accident, and she broke her nose which caused permanent structural damage. She was feeling insecure about her look and looked for a reliable and affordable solution, which caused her to choose plastic surgery. 

## Goals

* She felt like sharing her overall experience for informing other people who are contemplating having a similar surgery.

## Preconditions

* Melisa is a registered user.
* She uses this website time to time and while searching for her own condition, she was not able to come across a similar situation.	
* She logged in and the website is open in her browser.

##  Actions

1.	She is on the Home page.
2.	She clicks the “New Post” button. Post creation page opens.
3.	She enters the title, fills the body part, and adds an image of her before and after plastic surgery.
4.	She selects the related labels to make post be easily findable. Then, she clicks the “Post” button.
5.	The post appears in Home page. She logs out.


## Acceptance Criteria

* 1.1.1.6.3 Registered users shall be able to stay logged in.
* 1.1.2.2.1.1 Registered users shall provide a title when creating a post.
* 1.1.2.2.1.2 Registered users shall provide a description when creating a post.
* 1.1.2.2.1.3 Registered users shall provide a post type label when creating a post.
* 1.1.2.2.1.4 Registered users shall be able to add any number of labels to their posts.
* 1.1.2.2.1.5 Registered users shall be able to add media to their posts.
* 1.2.2.1.1 Labels shall have a unique name.
* 1.2.2.1.2 Labels shall have a label type.
* 1.2.2.3.1 Post preview shall act as a hyperlink to the post that it belongs to.
* 1.2.4.1 Every account shall have a home feed.
* 1.2.4.2 Home feed shall be a list of post previews.
* 2.3.1 The application shall be available as a native website via modern web browsers.

## Mockup #1

1. She already logged in and the website is open in her browser.

![sayfa1](https://user-images.githubusercontent.com/74210334/161385131-235b7d62-2780-4829-b7be-0ac0b7c3c82d.png)

2. She clicks the "New Post" button and post creation page opens.

![sayfa2](https://user-images.githubusercontent.com/74210334/161385270-0fa880f5-5efa-452d-8992-2ae906cee6dd.png)

3. She enters the title, fills the body part, and adds an image of her before and after plastic surgery.

![sayfa3](https://user-images.githubusercontent.com/74210334/161385168-f2ddd1a6-8d2e-4514-8dcf-e269db0c3ec3.png)

4. She selects the related labels to make post be easily findable. Then, she clicks the “Post” button.

![sayfa4](https://user-images.githubusercontent.com/74210334/161385192-899c0de2-a905-41bc-b810-3662b4dece76.png)

5. The post appears in Home page.

![sayfa5](https://user-images.githubusercontent.com/74210334/161385220-f03fb5af-e606-499b-aa2d-3234c94aea07.png)

## Scenario #2

### Gizem Öztürk

<img src="https://user-images.githubusercontent.com/45121414/159352530-be6bb299-951d-4518-94f0-9654946618e8.jpeg"  width="250" height="250" />

## Persona

* Age: 19
* Job: Arts Student
* Interests: Gardening, Photography, Boxing
* Province: İzmir / Turkey

## Story 

* She loves the nature and taking pictures. She has had saved enough for an abroad trip and recently been to Japan and took some awesome shots. While returning home she thought it would be great to plant some Sakura trees ,that she admired most, to her garden so she brought some seeds. After 10 weeks the seeds sprouted and she was very excited about it. But unfortunately she felt itchy on her hands. She wanted to find out if the reason was the seedlings and if she was allergic to sakura.

## Goals

* She wants to get a quick response from the app therefore uses the Chatbot feature.
* She wants to find out if there were any prior shared experiences on the platform.

## Preconditions

* Gizem is a registered user.
* She is logged in to the website.
* She is currently at the Home Page.
* She knows where the Chatbot is placed but she had never used it before.

## Actions
1. She clicks on the "Chatbot".
1. She selects "Search for Experiences" on the prompt.
1. She selects "Keyword" on the prompt.
1. She types "sakura" as a keyword in Chatbot.
1. Chatbot redirects her to search page with "sakura" related posts.
1. She reads 2 experiences shared on the platform.
1. She decides to see a doctor for treatment and logs out.

## Acceptance Criteria

* 1.1.1.6.1 Registered users shall be able to log in by providing their password with either the username, phone number, or the email of their account.
* 1.1.1.6.4 Registered users shall be able to log out from the application.
* 1.1.2.1.1 Users shall be able to search for any number searchables.
* 1.1.2.2.4 Viewing a Post (with all subrequirements).
* 1.1.2.3.4 Viewing a Comment (with all subrequirements).
* 1.1.4.1 Users shall be able to ask predetermined questions to the chatbot.
* 1.1.4.2 Users shall be able to choose a predetermined answer to the follow-up questions of the chatbot.
* 1.1.4.3 Users shall be able to acquire information from the chatbot depending on their answers to the questions asked by the chatbot.
* 1.2.2.3.1 Post preview shall act as a hyperlink to the post it belongs to.
* 1.2.3.1 Chatbot shall have a set of questions that are predetermined in the system that the users can select to ask the chatbot.
* 1.2.3.2 The predetermined questions that the chatbot presents should be about how to use the app.
* 1.2.3.3 The chatbot shall have a set of predetermined follow-up questions that the users can select to get more detailed information about the topic or to ask about another topic.
* 1.2.3.4 Chatbot questions are semantically linked to each other in order to clarify the topic which the user is looking for.
* 1.2.3.5 Chatbot shall give information on the related topic depending on the questions selected by the user.
* 1.2.3.6 The information presented by the chatbot should contain information about the location or the functionality of a certain feature of the app.
* 1.2.4 Home Feed (with all subrequirements).
* 2.3.1 The application shall be available as a native website via modern web browsers.
* 2.3.5 The application shall support the English characters.

## Mockup #2

1. She clicks on the "Chatbot".

![1](https://user-images.githubusercontent.com/74202057/161434124-256641fa-1a19-47a6-857a-61931f23c78d.png)

2. She selects "Search for Experiences" on the prompt.

![2](https://user-images.githubusercontent.com/74202057/161434099-813bfe65-d2b1-4039-b026-49d0a8d235df.png)

3. She selects "Keyword" on the prompt.

![3](https://user-images.githubusercontent.com/74202057/161434126-e98448eb-6279-4727-a7ff-71a8bb74948d.png)

4. She types "sakura" as a keyword in Chatbot.

![5](https://user-images.githubusercontent.com/74202057/161434158-da4fb951-ea89-4005-bb32-0bfb5b8be46e.png)

5. Chatbot redirects her to search page with "sakura" related posts.

![6](https://user-images.githubusercontent.com/74202057/161434163-f3f68107-6752-4708-aca5-5e0eff250b28.png)

6. She reads 2 experiences shared on the platform.

![7](https://user-images.githubusercontent.com/74202057/161434193-9dca46d6-3b68-47d4-807d-52ecaa43db8c.png)

![8](https://user-images.githubusercontent.com/74202057/161434196-24b0e6e7-f474-4121-85a8-4699cbc39350.png)

7. She decides to see a doctor for treatment and logs out.

![9](https://user-images.githubusercontent.com/74202057/161434204-de705f77-121c-42a8-bfc5-27762ca54e69.png)

## Scenario #3

### John Sucuksever

<img src="https://user-images.githubusercontent.com/74202008/159582930-e59b4da3-e498-45ba-b33c-e389e4cb7662.png" width=20% height=20%>

## Persona

* Age: 45
* Job: Obstetrician
* Interests: Biking, Hiking, Wrist watches
* Province: Wisconsin, USA

## Story 

* John gets a notification of a post from a woman who gave birth to her first child 3 months ago. She wants to lose her extra pounds with a diet she found on the web, but she is concerned about how it would affect her breast-feeding. John wants to share his medical advice, also getting his friend Endocrinologist Ali’s opinion.

## Goals

* He wants to help a concerned mother.
* He wants to become a high ranked doctor in the forum.

## Preconditions

* John is a doctor-type user on the platform.
* John is logged in to his account on his phone.
* John’s mobile notifications are turned on.
* There is a post about which John got a notification.
* Ali is a doctor-type user with nickname: DrAliDiyarbakirli

##  Actions

1. John clicks on the notification
2. He comes across the relevant post
3. He clicks to the part where he can write his comment.
4. He writes his advice and mentions a colleague.
5. He clicks the “Reply” button.
6. 2 days later he gained the “10th upvote” batch after his comment getting 10 upvotes.

## Acceptance Criteria

* 1.1.1.3.12 Registered users shall be able to turn on the notifications feature in order to receive notifications related to posts.
* 1.1.1.6.3 Registered users shall be able to stay logged in.
* 1.1.2.2.1.7 Registered users shall be able to mention other registered users in the description of their post.
* 1.1.2.2.5.1 Registered users shall be able to upvote posts.
* 1.1.2.2.5.2 Registered users shall be able to downvote posts.
* 1.1.2.2.5.3 Registered users shall be able to unvote posts.
* 1.1.2.3.1.1 Registered users shall be able to comment under a post.
* 1.2.1.2 Upvotes a user's posts and comments get shall increase their account's reputation.
* 1.2.5.2 When a notification of a post is clicked by the user, it should take the user to the post preview of the post.

## Mockup #3

| 1. John receives a notification  | 2. He taps the notification and he sees the post | 3. He taps the "Create a Reply" button |
| :---: | :---: | :---: |
| ![notification](https://user-images.githubusercontent.com/74202008/159579751-cb6417f5-93bf-4adf-89e9-b98818f76e28.png) | ![frame1](https://user-images.githubusercontent.com/74202008/159580784-b36a2509-9712-412e-a3e4-86f1329c0cb9.png) | ![frame2](https://user-images.githubusercontent.com/74202008/159581490-c74d4f90-dc1c-4668-b214-81a990477aaf.png) |
|4. He writes his response | 5. He taps "Post" and returns to the original post | 6. He receives a notification about his response |
|![frame3](https://user-images.githubusercontent.com/74202008/159581805-59d811b3-42bb-4d90-be75-306693ce673a.png)|![frame4](https://user-images.githubusercontent.com/74202008/159582712-ab5ad55a-6215-4230-b51d-073ef1dc07cb.png)|![frame5](https://user-images.githubusercontent.com/74202008/159582635-3c2f12e9-4963-4047-86af-b6e477e1c138.png)|

