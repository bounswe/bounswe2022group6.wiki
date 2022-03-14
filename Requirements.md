# **1. Functional Requirements**
## 1.1 User Requirements

<details>
<summary><b> 1.1.1 Basics </b></summary>

- 1.1.1.1 **<Topic 1>**

</details>

<details>
<summary><b>1.1.2 Interactions In Betweeen The Users and Forum</b></summary>

- 1.1.2.1 **<Topic 1>**
  * 1.1.2.1.1 A user should be able to search for information in the forum.
  * 1.1.2.1.2 A user should be able to share their experiences in the forum
  * 1.1.2.1.3 A user should be able to comment, upvote or downvote experiences shared by other users.
  * 1.1.2.1.4 A user should be able to report another user's post.
  * 1.1.2.1.5 Admin user type shall be able to monitor content of the forum.
  * 1.1.2.1.6 The range of file type and size that can be posted by the users shall be restricted (such as jpg, pdf, mp4, max size: 50MB)
  * 1.1.2.1.7 Users shall be verified by uploading their ID and checked by an admin before being able to post an experience in the forum.

  * 1.1.2.1.2 <Topic 1_Requirement 2>
- 1.1.2.2 **<Topic 2>**
</details>

<details>
<summary><b>1.1.3 Interactions In Betweeen The Users</b></summary>

- 1.1.3.1 A user shall be able to restricted if it is approved by 3 admins.
- 1.1.3.2 A user should be able to follow and get notifications from another user.
- 1.1.3.2 A user should be able to block other users.
- 1.1.3.2 A user shall get approved by 2 verified admins to change the user type (to doctor and admin)

</details>

## 1.2 System Requirements
<details>
<summary><b>1.2.1 Forum Requirements</b></summary>

* **1.2.1.1 Thread/Post Creation/Editing/Deletion**
  * 1.2.1.1.1 Users shall be able to create posts/threads on the forum.
  * 1.2.1.1.2 Each post shall have a type. The types should be “Experience”, “Question” or “Advice”.
  * 1.2.1.1.3 The users shall be able to add geolocation information to their posts.
  * 1.2.1.1.4 Users shall be able to edit or delete their own posts.
  * 1.2.1.1.5 Editing an existing post should require confirmation from the admins to prevent malicious intent.
  * 1.2.1.1.6 Users shall be able to add documents/images/videos to their posts via an add button.
  * 1.2.1.1.7 The addition of a document/image/video shall require a confirmation from the admins to prevent the posting of content that may be harmful.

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
<summary><b>1.2.2 Jet Doe</b></summary>

- 1.2.2.1 **<Topic 1>**
- 1.2.2.2 **<Topic 2>**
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

