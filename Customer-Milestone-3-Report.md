##  Executive Summary

### Summary of project and overall status

Our project is an NBA Forum that users can create post related to the NBA and interact with others using properties like following, commenting on posts and liking post. Users can also store some posts that they might to want to check out later using the bookmark feature. Also, users can find information about NBA teams and players using the dedicated pages of teams and players. These informations are retrieved using Wikidata.

From the first milestone deadline until now, we updated requirements for project according to feedback, added diagrams to describe the structure of implementation and connections of the applications with users and implemented project to most of the requirements.

### Status of Requirements

You can find our initial requirements [here](https://github.com/bounswe/bounswe2024group4/wiki/Requirements), below list is made using this page. And [here](https://github.com/bounswe/bounswe2024group4/wiki/Final-Software-Requirement-Specifications) is the link for our final requirements which is completely matching the information below.

<details>
<summary>1. Functional Requirements</summary>

<details>
<br>
<summary>1.1 User Requirements</summary>

<details>
<summary>1.1.1 Member Requirements</summary>

<details>
<summary>1.1.1.1 Authentication</summary>

- 1.1.1.1.1 - Mostly done (not checking whether the email address exists or not)
- 1.1.1.1.2 - Done
- 1.1.1.1.3 - Done
- 1.1.1.1.4 - Not done
- 1.1.1.1.5 - Mostly done (can't change username)
- 1.1.1.1.6 - Done

</details>

<details>
<summary>1.1.1.2 Account</summary>

- 1.1.1.2.1 - Done with changes (not able to edit username on web and mobile, not able to edit profile picture on mobile, able to see number of followers and followed people on web and mobile, able to see list of these in web)
- 1.1.1.2.2 - Not done
- 1.1.1.2.3 - Not done
- 1.1.1.2.4 - Not done
- 1.1.1.2.5 - Not done

</details>

<details>
<summary>1.1.1.3 User activities</summary>

- 1.1.1.3.1 - Done
- 1.1.1.3.2 - Done
- 1.1.1.3.3 - Done

</details>

<details>
<summary>1.1.1.4 Member activities</summary>

- 1.1.1.4.1 - Done
- 1.1.1.4.2 - Mostly done (can't post videos)
- 1.1.1.4.3 - Done
- 1.1.1.4.4 - Not done
- 1.1.1.4.5 - Done
- 1.1.1.4.6 - Done
- 1.1.1.4.7 - Done
- 1.1.1.4.8 - Done

</details>

</details>

<details>
<summary>1.1.2 Guest Requirements</summary>

<details>
<summary>1.1.2.1 Guest activities</summary>

- 1.1.2.1.1 - Mostly done (can't view user posts)

</details>

</details>

</details>

<details>
<summary>1.2 System Requirements</summary>

<details>
<summary>1.2.1 Main page</summary>

- 1.2.1.1 - Done
- 1.2.1.2 - Not done
- 1.2.1.3 - Done
- 1.2.1.4 - Partially done (only following feed)
- 1.2.1.5 - Not done
- 1.2.1.6 - Not done

</details>

<details>
<summary>1.2.2 Team pages</summary>

- 1.2.2.1 - Done with extra (also show division)
- 1.2.2.2 - Done

</details>

<details>
<summary>1.2.3 Player pages</summary>

- 1.2.3.1 - Done with changes (age replaced by date of birth, jersey number replaced by awards received)
- 1.2.3.2 - Done

</details>

<details>
<summary>1.2.4 Search constraints</summary>

- 1.2.4.1 - Done
- 1.2.4.2 - Not done (returns nothing when there is no match)
- 1.2.4.3 - Done
- 1.2.4.4 - Done with extra (returns user posts on web and mobile and users on web)
- 1.2.4.5 - Partially done (returns result if the query is contained in result)
- 1.2.4.6 - Not done
- 1.2.4.7 - Not done

</details>

<details>
<summary>1.2.5 Posts</summary>

- 1.2.5.1 - Mostly done (can't upload videos on web and mobile, can't upload images on mobile)
- 1.2.5.2 - Partially done (only web has the feature)
- 1.2.5.3 - Partially done (user has to specify the word to contain the link, only available in web)

</details>

<details>
<summary>1.2.6 Profile Page</summary>

- 1.2.6.1 - Done
- 1.2.6.2 - Done

</details>

</details>

</details>

<details>
<summary>2. Non-Functional Requirements</summary>

<details>
<summary>2.1 Accessibility & Availability</summary>

- 2.1.1 - Done
- 2.1.2 - Done
- 2.1.3 - Mostly done (mobile has some additional features missing)

</details>

<details>
<summary>2.2 Performance & Reliability</summary>

- 2.2.1 - Not tested
- 2.2.2 - Mostly done (Wikidata API retrievals may fail)
- 2.2.3 - Not done

</details>

<details>
<summary>2.3 Privacy</summary>

- 2.3.1 - Not done
- 2.3.2 - Not done
- 2.3.3 - Not done

</details>

<details>
<summary>2.4 Security</summary>

- 2.4.1 - Not tested
- 2.4.2 - Not tested
- 2.4.3 - Done

</details>

<details>
<summary>2.5 Scalability</summary>

- 2.5.1 - Not done
- 2.5.2 - Done
- 2.5.3 - Not tested

</details>

<details>
<summary>2.6 Maintainability</summary>

- 2.6.1 - Not tested
- 2.6.2 - Done
- 2.6.3 - Done

</details>

<details>
<summary>2.7 Compatibility</summary>

- 2.7.1 - Done
- 2.7.2 - Done
- 2.7.3 - Not tested

</details>

</details>



### Basic Functionalities of the Mobile Application
The basic functionality of the application -mobile part- is explained with the screenshots [here](https://github.com/bounswe/bounswe2024group4/wiki/Basic-Functionalities-%E2%80%90-Scenario-Mobile).

### Basic Functionalities of the Web Application

The basic functionality of the application -web part- is explained with the screenshots [here](https://github.com/bounswe/bounswe2024group4/wiki/Basic-Functionalities-%E2%80%90-Scenario-Web).

### List the status of deliverables and URLs

| Deliverable | Status     | Due Date   | Related Link |
|-------------|-------------|-------------|------------|
| Repo | Delivered on time | 17 May 2024 at 22:00 | [Repo](https://github.com/bounswe/bounswe2024group4) |
| Release Tag | Delivered on time | 17 May 2024 at 22:00 | [Release Tag 2](https://github.com/bounswe/bounswe2024group4/releases/tag/Group4-Practice-App-Release-v0.2) |
| Application Deployed using Docker | Delivered on time | 17 May 2024 at 22:00 | [http://64.226.89.39:3000](http://64.226.89.39:3000) |
| APK file for Mobile Application | Delivered on time | 17 May 2024 at 22:00 | Assets part of [Release Tag 2](https://github.com/bounswe/bounswe2024group4/releases/tag/Group4-Practice-App-Release-v0.2) |
| Documented API | Delivered on time | 19 May 2024 at 12:00 | [http://64.226.89.39:8000/swagger/](http://64.226.89.39:8000/swagger/) |
| Final SRS | Delivered on time | 19 May 2024 at 12:00 | [Final SRS](https://github.com/bounswe/bounswe2024group4/wiki/Final-Software-Requirement-Specifications) |
| Final Design Diagrams | Delivered on time | 19 May 2024 at 12:00 | [Final Use Case Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Final-Use-Case-Diagrams) [Final Sequence Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Final-Sequence-Diagrams) [Final Class Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Final-Class-Diagram) |
| Project Plan | Delivered on time | 19 May 2024 at 12:00 | [Github Roadmap](https://github.com/orgs/bounswe/projects/47/views/4) |
| RAM | Delivered on time | 19 May 2024 at 12:00 | [RAM](https://github.com/bounswe/bounswe2024group4/wiki/Milestone3-RAM) |
| Meeting Notes | Delivered on time | 19 May 2024 at 12:00 | [Meeting Notes 11](https://github.com/bounswe/bounswe2024group4/wiki/Meeting-11-Notes-%E2%80%90-08.05.2024) [Meeting Notes 12](https://github.com/bounswe/bounswe2024group4/wiki/Meeting-12-Notes-%E2%80%90-13.05.2024) |
### How to Build and Deploy the Application Using Docker
* Information regarding this can be found in the [README](https://github.com/bounswe/bounswe2024group4/blob/main/README.md)

### Information Needed to Test the Application
- The mobile application does not function when the device is connected to eduroam.
- If you want to test the application with already existing users you can use the following username, passwords:
 - Username: berat_y <br>
Password: Abcde*123
 - Username: kaan4  <br>
Password: Abcde1234* 
- Username: Buse <br>
Password: Buse1234*

### Lessons learned from the evaluation of tools and Processes used for team management
#### Expo
We believed expo would help us a lot at the beginning of the semester because none of us had experience with React Native and it was suggested on their website. It was working fine for us until we needed to generate the APK. At that point we saw that it was actually more difficult and causing some problems. Also, we couldn't do it with one Expo account as it was making us wait for 1.5 hours before building the app because we were using a free account. So we needed to open another account to make build much faster. All in all it was not as good as we hoped it would be.
#### Swagger
We learnt that Swagger should be part of the project from the beginning because it makes connecting the backend and frontend easier and also it makes keeping things in order easier. Also, it is very important to make the API understandable and maintainable.
#### DigitalOcean
Utilizing DigitalOcean as our cloud provider has been a good experience since our deployment in the previous milestone, and the final deployment was almost effortless as well. Spinning up a VM with DigitalOcean is very easy and provides a pleasant deployment experience.
#### Tailwind
Tailwind is the CSS library we used for styling our web app. It gives the ability to style the website directly from the HTML with preconfigured classes that can be combined to achieve styling. It was our first time using it but setting aside some weird behaviors such as wrapping a profile picture around link tags to achieve redirection resulting in making the profile picture ellipse shaped, it was joyful to use Tailwind as it provided a much needed peace of mind with styling.
#### Whatsapp
Whatsapp was good in the way that everyone in our team uses Whatsapp all the time and gets notified instantly. But the problem is missing the important texts within a group was very easy especially at the night before our demo session. We may use another group or another platform (maybe Discord) for more important messages/announcements.

### Challenges encountered and strategies
* **Configuring Swagger**: Establishing Swagger is crucial for linking the frontend and backend components. We encountered some challenges in this linkage, which we resolved through effective communication among team members and configuring Swagger subsequently.
* **Synchronization**: There were lots of changes during the implementation phase. We actually planned the phase in a good way, but there were unplanned details. So whenever something needed to change that was effecting the other teams as well (and it happened a lot) we needed to update each other all the time. We struggled a bit about that.

## Contributions by Team Members
### Zeynep Buse Aydın

#### My most important 3 issues
* I implemented the feed page including posts of the followed users. [issue#202](https://github.com/bounswe/bounswe2024group4/issues/202)
* I implemented liking and commenting on posts. [issue#216](https://github.com/bounswe/bounswe2024group4/issues/216)
* I implemented displaying the posts of the users on their profile pages. [issue#250](https://github.com/bounswe/bounswe2024group4/issues/250)
#### My most important 3 PRs
* I implemented the post page component in mobile.  [PR#257](https://github.com/bounswe/bounswe2024group4/pull/257)
* I implemented the feed page in mobile. [PR#220](https://github.com/bounswe/bounswe2024group4/pull/220)
* I implemented comment component. [PR#290](https://github.com/bounswe/bounswe2024group4/pull/290)
#### Wiki Personal Page: [Zeynep Buse Aydın](https://github.com/bounswe/bounswe2024group4/wiki/Zeynep-Buse-Ayd%C4%B1n).
#### API Functions I implemented
* [log_out](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L117)
I implemented the log_out endpoint that receives a get request, logs out the current user and returns a 200 HTTP Success response.
    * **Sample Call**
**Request URL:** http://64.226.89.39:8000/log_out/ <br>
**Request Method:** GET <br>
**Response Status Code:** 200 OK <br>
**Response Message:** Logged out successfully <br>

#### User Tests for Mobile I Created
* [Mobile Test Case 001](https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC001-%E2%80%90-Sign-Up)
* [Mobile Test Case 002](https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC002%E2%80%90--Log-In)
* [Mobile Test Case 006](https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC006-%E2%80%90-Like-Post)
* [Mobile Test Case 008](https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC008-%E2%80%90-Comment)
* [Mobile Test Case 009](https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC009-%E2%80%90-Create-Post)

#### Description of Other Significant Work
* I prepared the set up for mobile using react native and expo. 
* I generated the APK.
* I implemented the feed page, posts, comments and the functionalities liking a post/comment, commenting on a post, following/unfollowing a user on mobile. I also helped implementing profile pages and search results page.

#### Challenges I Encountered
In this milestone I encountered lots of package and compatibility issues. I solved the package problems with using other packages :smile:. There were also lots of bugs that I needed to take care of. But the biggest challenge for me was to create the APK. I nearly spent 5 hours for that before I figured out with my friends in CMPE lounge it wasn't working just because eduroam was blocking our application.

***


### Ahmet Batuhan Canlı
#### My important issues 
- [Create Create a post page and hyperlinks](https://github.com/bounswe/bounswe2024group4/issues/255)
- [Create Feed Page](https://github.com/bounswe/bounswe2024group4/issues/288)
#### Pull requests
- [Feed implementation and bugfix for hyperlinks](https://github.com/bounswe/bounswe2024group4/pull/291)
- [Create a Post page implementation with hyperlink and edit post component to show hyperlinks correctly](https://github.com/bounswe/bounswe2024group4/pull/256)

#### User Tests I Created
* [TC102 - Log In](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC102-%E2%80%90-Log-In)
* [TC103 ‐ Create Post](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC103-%E2%80%90-Create-Post)
* [TC108 ‐ Bookmark Unbookmark a Post](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC108-%E2%80%90-Bookmark---Unbookmark-a-Post)
* [TC111 ‐ Edit Profile](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC111-%E2%80%90-Edit-Profile)

#### Challenges I Encountered
My biggest challenge was implementing the hyperlinks.I put so much effort to make them properly.Also 1 day before the demo our search endpoint 
changed so there was a bug in hyperlinks.I managed to solve it but it was challenging.

#### Personal Page 
* [Ahmet Batuhan Canlı](https://github.com/bounswe/bounswe2024group4/wiki/Ahmet-Batuhan-Canlı)

***

### Fatih Demir
#### The three important issues :
- [Profile Pages Backend](https://github.com/bounswe/bounswe2024group4/issues/195)
- [Like and Bookmark Backend](https://github.com/bounswe/bounswe2024group4/issues/224)
- [Follow Unfollow](https://github.com/bounswe/bounswe2024group4/issues/311)

#### The three important pull requests :
- [Like and Bookmark](https://github.com/bounswe/bounswe2024group4/pull/228)
- [Profile Page Endpoints](https://github.com/bounswe/bounswe2024group4/pull/197)
- [Unit Tests](https://github.com/bounswe/bounswe2024group4/pull/246)

#### Wiki Personal Page : [Fatih Demir](https://github.com/bounswe/bounswe2024group4/wiki/Fatih-Demir)

#### API Functions I Implemented
- [sign_up](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L38)
Purpose: Handles user sign-up requests.
Method: Accepts POST requests containing username, email, and password. Checks if the provided email and username are available. Creates a new user if they are unique.

- [like_or_unlike_post](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L206)
Purpose: Handles liking or unliking a post.
Method: Accepts POST requests to like or unlike a post identified by post_id. Creates or deletes a LikePost object associated with the user and post.

- [like_or_unlike_comment](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L236)
Purpose: Handles liking or unliking a comment.
Method: Accepts POST requests to like or unlike a comment identified by comment_id. Creates or deletes a LikeComment object associated with the user and comment.

- [bookmark_or_unbookmark_post](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L270)
Purpose: Handles bookmarking or unbookmarking a post.
Method: Accepts POST requests to bookmark or unbookmark a post identified by post_id. Creates or deletes a Bookmark object associated with the user and post.

- [user_followings](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L384)
Purpose: Retrieves the list of users that the current user is following.
Method: Retrieves followings associated with the current user and constructs a JSON response containing user IDs and usernames.

- [user_followers](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L414)
Purpose: Retrieves the list of users following the current user.
Method: Retrieves followers associated with the current user and constructs a JSON response containing user IDs and usernames.

- [get_users_like_post](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L461)
Purpose: Retrieves users who liked a specific post.
Method: Queries LikePost objects related to the given post and constructs a JSON response containing user IDs and usernames.

- [get_bookmarked_post_ids](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L508)
Purpose: Retrieves IDs of posts bookmarked by the current user.
Method: Queries Bookmark objects related to the current user and constructs a JSON response containing post IDs.

- [profile_view_edit_auth](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L560)
Purpose: Handles profile view and edit requests for the authenticated user.
Method: For POST requests, updates user profile information based on provided data. For GET requests, retrieves and returns the authenticated user's profile information.

- [profile_view_edit_others](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L641)
Purpose: Handles profile view requests for other users.
Method: Retrieves and returns profile information of the specified user including basic details, follower and following counts, and posts.

- [reset_password](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L669)
Purpose: Handles password reset requests.
Method: Accepts POST requests with email or username and a new password. Resets the password for the specified user.

- [follow_user](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L727)
Purpose: Handles requests to follow a user.
Method: Accepts POST requests to follow the user specified by username. Creates a new follow instance if not already following.

- [unfollow_user](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L770)
Purpose: Handles requests to unfollow a user.
Method: Accepts POST requests to unfollow the user specified by username. Deletes the follow instance if already following.

- [feed](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L807)
Purpose: Retrieves posts for the current user's feed.
Method: Retrieves posts from users that the current user is following and their own posts, then constructs a JSON response containing post IDs.


#### All Unit Tests

- [All Unit Tests](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#descriptions-of-unit-tests)

#### Unit Tests I Implemented


- [SignUpViewTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#signupviewtestcase)

- [UserLoginTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#userlogintestcase)

- [PostsTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#poststestcase)

- [CreateCommentTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#createcommenttestcase)

- [LikeOrUnlikePostTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#likeorunlikeposttestcase)

- [LikeOrUnlikeCommentTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#likeorunlikecommenttestcase)

- [BookmarkOrUnbookmarkPostTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#bookmarkorunbookmarkposttestcase)

- [PostDetailTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#postdetailtestcase)

- [UserFollowingsTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#userfollowingstestcase)

- [UserFollowersTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#userfollowerstestcase)

- [GetBookmarkedPostIdsTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#getbookmarkedpostidstestcase)

- [ProfileViewEditAuthTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#profilevieweditauthtestcase)

- [ProfileViewEditOthersTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#profilevieweditotherstestcase)

- [ResetPasswordTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#resetpasswordtestcase)

- [FollowUserTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#followusertestcase)

- [UnfollowUserTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#unfollowusertestcase)

- [FeedTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#feedtestcase)

- [SearchTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#searchtestcase)

- [PlayerViewTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#playerviewtestcase)

- [SessionViewTestCase](https://github.com/bounswe/bounswe2024group4/wiki/Descriptions-of-Unit-Tests#sessionviewtestcase)


#### Description of Other Significant Work

- I also worked on fixing the bugs that arose during development and testing.

#### Challenges I Encountered

- One challenge I face is attempting to write API endpoints without prior knowledge of the fields that should be returned.

***

### Bilge Kaan Güneyli 

#### My Three Most Important Issues
- Implement API endpoint for player pages [[#141]](https://github.com/bounswe/bounswe2024group4/issues/141) and Implement API endpoint for team pages [[#140]](https://github.com/bounswe/bounswe2024group4/issues/140) 
(given as one because the work was very similar)
- Implement retrieving information from Wikidata for search part [[#122]](https://github.com/bounswe/bounswe2024group4/issues/141) and Implement API endpoint for team pages [[#140]](https://github.com/bounswe/bounswe2024group4/issues/122)
- Implement adding picture to posts [[#196]](https://github.com/bounswe/bounswe2024group4/issues/196)

#### My Three Most Important Pull Requests
- team/player pages api [[#143]](https://github.com/bounswe/bounswe2024group4/pull/143)
- Searching team and player [[#135]](https://github.com/bounswe/bounswe2024group4/pull/135)
- Adding image to profile and post [[#201]](https://github.com/bounswe/bounswe2024group4/pull/201)

#### Wiki Personal Page : [Bilge Kaan Güneyli](https://github.com/bounswe/bounswe2024group4/wiki/Bilge-Kaan-Güneyli)

#### Used Third-Party APIs
- Wikidata API: Used for some of the important features of the project. These features are extracting player and team information for search result and extracting extended information about teams and players to display in the dedicated pages. There are two ways of querying Wikidata API which are sending SPARQL queries directly or sending id/name of the page that we want to retrieve information from. We are using both these approaches according to the needs of the pages.

#### API Functions I Implemented

Main Contributor:
- [player](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L1168): Receives Wikidata ID of a current or previous NBA player and sends a request to Wikidata API using this ID. From there, the API receives and returns the information which will be displayed on the player page (name, image, height, date of birth, instagram account, teams played for and dates, positions, awards received and dates)
- [post](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L148): Receives user post as input and inserts the necessary data (user id, username, content, image, creation time) to the database.
- [search](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L866): Receives user query text as input and searches for NBA teams, players, users of app and user posts that contain the query and returns lists of each. Also, returns small information about players (height, date of birth). Search for players and teams is made using the Wikidata API.
- [team](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L1009): Receives Wikidata ID of a current or previous NBA team and sends a request to Wikidata API using this ID. From there, the API receives and returns the information which will be displayed on the player page (name, logo, conference, coach, division, venue	name, venue latitude, venue longitude).

Helper:
- post_detail
- profile_view_edit_auth

#### Description of Other Significant Work
I made a deploy test with [Berat](https://github.com/bounswe/bounswe2024group4/wiki/Customer-Milestone-3-Report#berat-yılmaz) to make sure that when the project is deployed we would be able to receive and display images in the program. I also helped [Berat](https://github.com/bounswe/bounswe2024group4/wiki/Customer-Milestone-3-Report#berat-yılmaz) for the final deployment. In addition, I helped [Buse](https://github.com/bounswe/bounswe2024group4/wiki/Customer-Milestone-3-Report#zeynep-buse-aydın) generating the APK.

#### Challenges I Encountered
Biggest challenge I encountered was making sure that search results and team/player pages were working fast. Since we were retrieving so much information we had to send too many requests and that was making the work slow. So, I tried creating big queries to lower the number of Wikidata call but that made the program way slower than before. Therefore, I returned back to the previous approach. 
Also, keeping synced with other teams was difficult because people were not available all the time so, sometimes we feel out of sync and some difficulties appeared. And sometimes when I have implemented an endpoint but frontend was not done yet (since they had to wait for me) I was not able to see whether my code was working or not.

***

### Murat Can Kocakulak 

**Three important issues**

* Implement Swagger API for the project [#227](https://github.com/bounswe/bounswe2024group4/issues/227)
* Edit Post and post_detail parts [#225](https://github.com/bounswe/bounswe2024group4/issues/225) 
* Implement comment part [#226](https://github.com/bounswe/bounswe2024group4/issues/226)


**Three most important pull requests:**

* Swagger API [#280]( https://github.com/bounswe/bounswe2024group4/pull/280) 
* Post_detail and Post structure  [#229]( https://github.com/bounswe/bounswe2024group4/pull/229) 


[Wiki Personal Page]( https://github.com/bounswe/bounswe2024group4/wiki/Murat-Can-Kocakulak)   


**API Functions I implemented**


* [log_in]( https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L93)   
Developed a secure log-in function that authenticates users, ensuring only authorized access to the platform.


* [create_comment]( https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L175)   
Designed and implemented the function to handle the creation of comments on posts. This function processes user input, validates data, and integrates seamlessly with the post functionality to update comments dynamically.

* [post_detail](https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L319)   
Detailed post retrieval function that returns crucial data required by the frontend. This includes comments (with their id, content, liked_by_user status, likes_count, username, and user profile picture), post details, username, creation date, like count, and user profile picture. This comprehensive approach ensures that the frontend has all necessary information for displaying post details effectively.


Also worked on [post]( https://github.com/bounswe/bounswe2024group4/blob/main/backend/nba_app/views.py#L148)   behind [Bilge Kaan]( https://github.com/bounswe/bounswe2024group4/wiki/Bilge-Kaan-G%C3%BCneyli). This involved backend integration and ensuring that the post feature is scalable and efficient.


#### Description of other work:
I have created the RAM part of the milestone3


#### Challenges I Encountered:
One of the primary challenges I faced was creating Swagger schemas for every view function. Each function had unique variables and methods, requiring a varied approach for accurate documentation. This process was complex but crucial for ensuring that our API is well-documented and accessible.

***

### Talha Ordukaya

### My most important 3 issues
* I implemented the post-creation page UI. [issue#192](https://github.com/bounswe/bounswe2024group4/issues/192)
* I implemented the functionality of bookmarking a post and a page for bookmarked posts. [issue#217](https://github.com/bounswe/bounswe2024group4/issues/217)
* I implemented the post-creation page with functionalities. [issue#248](https://github.com/bounswe/bounswe2024group4/issues/248)
### My most important 2 PRs
* I implemented the post-creation page component for mobile.  [PR#274](https://github.com/bounswe/bounswe2024group4/pull/274)
* I implemented the bookmarking-post functionality for mobile. [PR#286](https://github.com/bounswe/bounswe2024group4/pull/286)
### Wiki Personal Page: [Talha Ordukaya](https://github.com/bounswe/bounswe2024group4/wiki/Talha-Ordukaya).

#### Description of Other Significant Work
* I made designs for mobile application UI in Figma.
* I implemented create a new post page.
* I implemented bookmarking functionality and bookmarked posts page.
* I tried to generate APK.
* I created user tests for follow/unfollow and bookmark a post.

#### Challenges I Encountered
The most challenging part of this project was solving bugs in the code that I did not write. It was tough to understand my friend's codes and then change them. Another challenging part was creating the APK. There were lots of package errors and many other errors. Writing code from zero was not that part of this project. Because now we are used to React Native and also to our project.

***

### Ceyhun Sonyürek

### My most important 3 issues

* Implement a player page in frontend. [#165](https://github.com/bounswe/bounswe2024group4/issues/165)
* Implement a search result page in frontend. [#237](https://github.com/bounswe/bounswe2024group4/issues/237)
* Implement bookmarks page in frontend. [#242](https://github.com/bounswe/bounswe2024group4/issues/242)

### My most important 3 PRs

* Team and player pages for frontend [#164](https://github.com/bounswe/bounswe2024group4/pull/164)
* Search result page added in frontend [#249](https://github.com/bounswe/bounswe2024group4/pull/249)
* Bookmarks page added to menu in frontend [#269](https://github.com/bounswe/bounswe2024group4/pull/269)

#### Wiki Personal Page : [Ceyhun Sonyürek](https://github.com/bounswe/bounswe2024group4/wiki/Ceyhun-Sony%C3%BCrek)

### User tests I created for Frontend

* [TC101 - Sign Up](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC101-%E2%80%90-Sign-Up)
* [TC104 ‐ See Other's Profile](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC104-%E2%80%90-See-Other's-Profile)
* [TC105 ‐ Follow-Unfollow](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC105-%E2%80%90-Follow-Unfollow)
* [TC109 ‐ Like Comment](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC109-%E2%80%90-Like-Comment)
* [TC110 - Search](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC110-%E2%80%90-Search)

#### Description of Other Significant Work

* Enhanced search results page to display more than one teams, players and users.

* Fixed bugs occured after change of some endpoints to improve response time of team and player pages and search functionality.

#### Challenges I Encountered

Main challenges that I faced were fixing data fetching issues from the backend that caused incorrect information to display and designing a user interface that was both functional and attractive. I resolved the data issues by correcting the retrieval process and improved the UI through iterative design and feedback. Also, sometimes I encountered package and compatibility errors that causes backend be corrupted on my local and slows me down. I dealt these issues but I was unable to sleep on some days.

***

### Nurullah Uçan   

### My most important 3 issues
* Implement Others Profile Page. [#273](https://github.com/bounswe/bounswe2024group4/issues/273)
* Implement Edit Profile Page. [#272](https://github.com/bounswe/bounswe2024group4/issues/272)
* Implement search results page. [#223](https://github.com/bounswe/bounswe2024group4/issues/223)
### My most important 3 PRs
* Mobile profile page.  [#277](https://github.com/bounswe/bounswe2024group4/pull/277)
* Mobile search results. [#276](https://github.com/bounswe/bounswe2024group4/pull/276)
* Mobile add new password [#296](https://github.com/bounswe/bounswe2024group4/pull/296)
### Wiki Personal Page: [Nurullah Uçan](https://github.com/bounswe/bounswe2024group4/wiki/Nurullah-U%C3%A7an).

* User tests have been created for search and edit profile functionalities. [Mobile Test Case 003]( https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC003-%E2%80%90-Search)
[Mobile Test Case 005]( https://github.com/bounswe/bounswe2024group4/wiki/Mobile-TC005-%E2%80%90-Edit-Profile)

#### Description of Other Significant Work
* I worked on creating the profile, edit profile, others' profiles, and search results pages, along with their respective functionalities, striving to fulfill their intended purposes.

#### Challenges I Encountered
At times, I devoted considerable time to implementing specific functionalities, facing challenges throughout the process. Of particular significance were challenges related to API calls. Sometimes, I managed to resolve them independently, while other times, I sought assistance from my team members. I frequently encountered errors attributed to the emulator, initially attributing them to the code I had written. However, I later realized that other factors were contributing to these errors.

***

### Berat Yılmaz

### My most important 3 issues

* Implement posts in frontend. [#234](https://github.com/bounswe/bounswe2024group4/issues/234)
* Implement profile editing in frontend. [#240](https://github.com/bounswe/bounswe2024group4/issues/240)
* Implement post specific page in frontend. [#241](https://github.com/bounswe/bounswe2024group4/issues/241)

### My most important 3 PRs

* Add profile pages [#235](https://github.com/bounswe/bounswe2024group4/pull/235)
* Add edit profile button to frontend [#265](https://github.com/bounswe/bounswe2024group4/pull/265)
* Add comments and post specific pages [#289](https://github.com/bounswe/bounswe2024group4/pull/289)

#### Wiki Personal Page : [Berat Yılmaz](https://github.com/bounswe/bounswe2024group4/wiki/Berat-Y%C4%B1lmaz)

### User tests I created for Frontend

* [TC106 - Like Post](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC106-%E2%80%90-Like-Post)
* [TC107 - Comment](https://github.com/bounswe/bounswe2024group4/wiki/Frontend-TC107-%E2%80%90-Comment)

#### Description of Other Significant Work

* Deployed the app multiple times to DigitalOcean, one for testing the image uploads and one for the final deployment, with the help of Bilge Kaan Güneyli.

* Implemented the post component which is utilized in feed, profile, bookmarks and the search results page. Implemented the profile page, and the post specific page where users can comment on posts.

#### Challenges I Encountered

Most significant challenge was designing and styling the UI as in this milestone's work I was already accustomed to workings of React, and as the designs of the pages in this milestone were more complicated with more UI items this part was harder. In the previous milestone I already set up the foundations for page routing and got experience with making API calls to the backend, so creating the connections with the backend for the pages I implemented was not that hard as it was in the previous milestone, but in this milestone the backend had much more endpoints that changed more frequently as they were more complicated and required an iterative development process, so I had to adapt to the changes in endpoints in the frontend code, which was another challenge of itself.

## Honor Code Statements

### ENTER YOUR NAME

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, ENTER YOUR NAME, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

### Murat Can Kocakulak

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Murat Can Kocakulak, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

### Zeynep Buse Aydın

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Zeynep Buse Aydın, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***

### FATİH DEMİR

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Fatih Demir, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***

### Bilge Kaan Güneyli

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Bilge Kaan Güneyli, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***

### Ceyhun Sonyürek

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Ceyhun Sonyürek, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***
### Nurullah Uçan

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Nurullah Uçan, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***

### Berat Yılmaz

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Berat Yılmaz, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***

### Ahmet Batuhan Canlı

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Ahmet Batuhan Canlı, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

***

### Talha Ordukaya

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Talha Ordukaya, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.