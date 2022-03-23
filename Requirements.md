# **1. Functional Requirements**
## 1.1 User Requirements

<details>
<summary><b> 1.1.1 Basics </b></summary>

- **1.1.1.1 Registration**

   - 1.1.1.1.1 Users shall be able to register with a non-taken username, password and e-mail. They also shall accept the KVKK / GDPR terms.
   - 1.1.1.1.2 User shall write password and e-mail twice to avert misinformation.
   - 1.1.1.1.3 Users should include real name & surname, whether they are a doctor or not, date of birth, state & province, ZIP code, phone number and a profile picture.
   - 1.1.1.1.4 Users shall verify their e-mail addresses within 5 minutes by clicking on the link that is sent to them.
 
- **1.1.1.2 Doctor Verification**

   - 1.1.1.2.1 Users shall provide a certificate of graduation or an equivalent document for promoting to a doctor. This step can be either done within registration or they can do it within account settings afterwards as stated in 1.1.1.3.3.
   - 1.1.1.2.2 The admins / moderators (?) should examine and return to the user within 24 hours.
  
- **1.1.1.3 Account Management**

   - 1.1.1.3.1 Users should be able to change their name, surname, password, date of birth, state & province, ZIP code, phone number and profile picture whenever they please.
   - 1.1.1.3.2 To complete changing password in 1.1.1.3.1 they shall verify it via e-mail, the rest of the changes can be done immediately.
   - 1.1.1.3.3 Users should be able to upload their certificate of graduation or an equivalent document in account settings for promoting to a doctor in the system.
   - 1.1.1.3.4 Users should be able to delete their accounts whenever they want.
   - 1.1.1.3.5 Users can change their notification settings to get updates about a post.

- **1.1.1.4 Log in / Log out**

   - 1.1.1.4.1 Users shall be able to log in to the system by entering either their username or e-mail and password.
   - 1.1.1.4.2 Users shall enter correct information within 5 tries, if not account should be locked for security.
   - 1.1.1.4.3 If the user is from the mobile environment, then they should provide their credentials once and then they should be directly redirected to home page for further log ins.
   - 1.1.1.4.4 Users shall be able to log out easily by clicking log out button.

- **1.1.1.5 Reset Password**

   - 1.1.1.5.1 Users who can't remember or just want to change their passwords shall click "Forgot Password?" option on log in screen.
   - 1.1.1.5.2 Users shall apply for password reset either by email or phone number (Since phone number is optional, they should have been entered this previously to use it.)
   - 1.1.1.5.3 Users should type in the code they were sent to the "Forgot Password" page.
   - 1.1.1.5.4 If the code is valid users shall be able to change their passwords, providing a different password from the previous one.
 
</details>

<details>
<summary><b>1.1.2 User Interactions</b></summary>

- 1.1.2.1 **Interactions In Between The User and Forum**
  * 1.1.2.1.1 A user shall be able to look for information in the forum with a search feature.
  * 1.1.2.1.2 A user shall be able to share their experiences in the forum.
  * 1.1.2.1.3 A user shall be able to comment, upvote or downvote experiences shared by other users.
  * 1.1.2.1.4 A user shall should be able to report another user's post.
  * 1.1.2.1.5 Admin user type shall be able to monitor content of the forum.
  * 1.1.2.1.6 The range of file type and size that can be posted by the users shall be restricted to as jpg, pdf, mp4, and max size: 50MB
  * 1.1.2.1.7 Users shall be verified by uploading their ID and checked by an admin before being able to post an experience in the forum.
  * 1.1.2.1.8 A doctor-type user gets as many points as their comment gets upvotes on the forum. 

- 1.1.2.2 **Interactions In Between The Users**
  * 1.1.2.2.1 A user shall be able to restricted if it is approved by 2 admin-type user.
  * 1.1.2.2.2 A user should be able to follow and get notifications from another user.
  * 1.1.2.2.3 A user should be able to block other users.
  * 1.1.2.2.4 A user shall get approved by 2 verified admin-type users to change its user type to doctor or admin.
  * 1.1.2.2.5 A doctor-type user shall be able to tag another doctor-type user in a reply by writing their nicknames after “@” sign in a post.
</details>

<details>
<summary><b>1.1.3 User Types</b></summary>


- 1.1.3.1 Guest User: General users without accounts who are only allowed to search and look at the posts in the system.
- 1.1.3.2 Registered Guest: General users with an account which allows them to search, post, comment, upvote and configure their site/app preferences.
- 1.1.3.3 Doctor: Users with sufficient medical training that are allowed to post using the "Advice" tag in order to provide reliable support to the users in need for medical consultation, in addition to all the permissions registered users have.
- 1.1.3.4 Admin: Users which have highest permissions, which allows them to verify doctors, remove content and ban users if necessary, in addition to all the permissions Registered Users have.
  
</details>

## 1.2 System Requirements
<details>
<summary><b>1.2.1 Forum Requirements</b></summary>

* **1.2.1.1 Thread/Post Viewing/Creation/Editing/Deletion**
  * 1.2.1.1.1 Users shall be able to create posts/threads on the forum.
  * 1.2.1.1.2 Each post shall have a type. The types should be “Experience”, “Question” or “Advice”.
  * 1.2.1.1.3 The users shall be able to add geolocation information to their posts.
  * 1.2.1.1.4 Users shall be able to edit or delete their own posts.
  * 1.2.1.1.5 Editing an existing post should require confirmation from the admins to prevent malicious intent.
  * 1.2.1.1.6 Users shall be able to add documents/images/videos to their posts via an add button.
  * 1.2.1.1.7 The addition of a document/image/video shall require a confirmation from the admins to prevent the posting of content that may be harmful.
  * 1.2.1.1.8 Users can view a post by clicking on its notification.

* **1.2.1.2 Advice Reliability**
  * 1.2.1.2.1 Creating a post with the type “Advice” should be exclusive to doctor-type users.
  * 1.2.1.2.2 Doctors should have a “Verified” banner to be separated from regular users.

* **1.2.1.3 Searching**
  * 1.2.1.3.1 There shall be a search bar where you can select labels from three categories, symptoms, diseases, and drugs. These labels shall be taken from a medical ontology and categorized accordingly.
  * 1.2.1.3.2 The search bar shall allow searching by the post type.
  * 1.2.1.3.3 The search bar shall allow searching by location.
  * 1.2.1.3.4 The search bar shall allow multiple selections of labels from each category.
  * 1.2.1.3.5 The results of a search shall be sorted by date or relevancy.

* **1.2.1.4 Filtering**
  * 1.2.1.4.1 There shall be a function to delete/block texts that includes blacklisted keywords.
  * 1.2.1.4.2 There shall be a page to add keywords to the blacklist.
  * 1.2.1.4.3 This function should be optimal and fast enough to not block other operations.
  * 1.2.1.4.4 Admins shall be able to review blocked texts and restore them if necessary.

* **1.2.1.5 Post/Thread Recommendation**
  * 1.2.1.5.1 When searching with a given set of labels, there shall be a recommended post/thread along with the search results.
  * 1.2.1.5.2 Deciding what to recommend shall be determined by the relational structure of the ontology that is used.
  * 1.2.1.5.3 Recommended post/thread does not have to have all of the labels that are being searched.
  * 1.2.1.5.4 Recommended posts/threads should be chosen from the most visited/used/commented-on posts/threads.

* **1.2.1.6 Report System**
  * 1.2.1.6.1 Users shall be able to report any post/thread.
  * 1.2.1.6.2 There shall be a categorization system from which the users can select why they are reporting content.
  * 1.2.1.6.3 There shall be an additional text box to further elaborate a report.
  * 1.2.1.6.4 There shall be a system exclusive to doctor-type users and admins where they can discuss reported content.
  * 1.2.1.6.5 Admins shall be able to remove a published text if necessary.
</details>



<details>
<summary><b>1.2.2 ChatBot Requirements</b></summary>

- 1.2.2.1 User should be verified by an admin to use chatbot.
- 1.2.2.2 User shall be able to ask questions any time.
- 1.2.2.3 There shall be some quick questions gathered by frequently asked questions.
- 1.2.2.4 There shall be a notification system to notify related users in case of emergency.
</details>

# **2. Non - Functional Requirements**
<details>
<summary><b>2.1 Security</b></summary>

- **2.1.1** Two-factor authentication should be used for users who try to log in to their accounts.

- **2.1.2** The system shall regularly check for malware.

- **2.1.3** Interactions in the website shall use SSL technology.

- **2.1.4** The system shall use the HTTPS protocol.

- **2.1.5** Users' personal information should be hidden to other members.
</details>

<details>

<summary><b>2.2 Response</b></summary>

- **2.2.1**  A request made to the server should be responded to in no more than 5 seconds.

</details>

<details>

<summary><b>2.3 Availability </b></summary>

- **2.3.1.** The application shall be available as a native website via modern web browsers.
- **2.3.2.** The application shall be available as a native mobile application on Android platforms.
- **2.3.3.** The application shall be dockerized.
- **2.3.4.** The application shall be deployable to a configurable server.
- **2.3.5.** The application shall support the English characters.
</details>

<details>

<summary><b>2.4 Reliability</b></summary>

- **2.4.1.** The system shall always run if not intentionally shut down.
- **2.4.2.** The application shall be portable and have a dedicated server.
- **2.4.3.** The server shall scale when needed.
</details>

<details>
<summary><b>2.5 Privacy</b></summary>

- **2.5.1.** The system shall store the data securely.
- **2.5.2.** The system shall provide a privacy policy to the users beforehand to inform what kind of data will be requested, how it will be stored, whom it will be shared with. 

</details>

