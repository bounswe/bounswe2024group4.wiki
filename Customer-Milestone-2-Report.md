##  Executive Summary

### Summary of project and overall status

Our NBA Forum project is a platform where basketball enthusiasts can connect and discuss their favorite teams and players. Users can sign up with an email and password, create unique usernames, and log in securely. They can customize their profiles, control privacy settings, follow other users and interact with posts by liking, bookmarking, commenting, and sharing. Guests who do not have an account on the platform can also display posts, team and player pages. The platform's main page displays the latest posts to view personalized feeds and has options to view popular content for the day. Team and player pages provide detailed information fetched from Wikidata API. Users can search for these team and player pages, profiles, posts or similar contents using advanced filters. Posts support text, images, and videos, with automatic redirection to relevant information pages. Each user has a profile page displaying their information and posts. The platform supports both web and Android interfaces with compatibility across browsers and devices.

From the first milestone deadline until now, we updated requirements for project according to feedback, added diagrams to describe the basic structure of implementation and connections of the applications with users and implemented project partially to achieve some features. Currently, no guest services are provided but users can sign up with authentication and their registration data can be inserted into database. So, users can sign in and display a simple main page that will be developed later. In addition to registration, login and demo feed features, users can search team and player pages that contain information retrieved from Wikidata with a search bar on the navigation bar above the web page or an another search page in the mobile application. Finally we dockerized frontend, backend and mobile parts of the project and deployed the application.

### List the status of deliverables

| Deliverable | Status     | Due Date   | Related Link |
|-------------|-------------|-------------|------------|
| Class Diagram | Delivered on time | 30 Apr 2024 at 22:00 | [Class Diagram](https://github.com/bounswe/bounswe2024group4/wiki/Class-Diagram) |
| Use Case Diagrams | Delivered on time | 30 Apr 2024 at 22:00 | [Use Case Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Use-Case-Diagrams) |
| Sequence Diagrams | Delivered on time | 30 Apr 2024 at 22:00 | [Sequence Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Sequence-Diagrams) |
| Updated Project Plan | Delivered on time | 30 Apr 2024 at 22:00 |[Github Roadmap](https://github.com/orgs/bounswe/projects/47/views/4)|
| Responsibility Assignment Matrix | Delivered on time | 30 Apr 2024 at 22:00 | [RAM](https://github.com/bounswe/bounswe2024group4/wiki/Milestone2-%E2%80%90-RAM)|
| MVP Implementation | Delivered on time | 30 Apr 2024 at 22:00 |------------|
| Customer Milestone 2 Report | On progress | 3 May 2024 at 22:00 | [Milestone Report](https://github.com/bounswe/bounswe2024group4/wiki/Customer-Milestone-2-Report) |


### Lessons learned from the evaluation of tools and Processes used for team management



### Challenges encountered and strategies



## Contributions by Team Members
### Zeynep Buse Aydın
* I created the sequence diagrams related to account (viewing own profile and editing profile). They can be found [here](https://github.com/bounswe/bounswe2024group4/wiki/Sequence-Diagrams#account). [[#75]](https://github.com/bounswe/bounswe2024group4/issues/75)
* I researched React Native for the mobile application and initialized the [mobile part](https://github.com/bounswe/bounswe2024group4/tree/main/mobile/NBAForum) of the repo. [[#82]](https://github.com/bounswe/bounswe2024group4/issues/82) [[#89]](https://github.com/bounswe/bounswe2024group4/pull/89)
* I implemented the overall page navigation of the application. [[#126]](https://github.com/bounswe/bounswe2024group4/pull/126), [[#146]](https://github.com/bounswe/bounswe2024group4/pull/146), [[#158]](https://github.com/bounswe/bounswe2024group4/pull/158), [[#163]](https://github.com/bounswe/bounswe2024group4/pull/163)
* I implemented the functionality of sign up, login and log out in mobile. I connected backend with mobile and handled authentication, and implemented a log out endpoint in backend. [[#116]](https://github.com/bounswe/bounswe2024group4/issues/116), [[#118]](https://github.com/bounswe/bounswe2024group4/pull/118), [[#133]](https://github.com/bounswe/bounswe2024group4/issues/133), [[#145]](https://github.com/bounswe/bounswe2024group4/pull/145)
* I implemented the search page including fetching the data from backend with [Nurullah Uçan](https://github.com/nucan25). [[#163]](https://github.com/bounswe/bounswe2024group4/pull/163)
* I implemented the team and player pages with [Nurullah Uçan](https://github.com/nucan25). [[#162]](https://github.com/bounswe/bounswe2024group4/issues/162), [[#167]](https://github.com/bounswe/bounswe2024group4/pull/167)
#### Challenges I Encountered
The design process was smooth in my opinion. However, during the initial implementation I struggled and put so much effort. Nobody in our mobile team was familiar with React Native, and it was my first time implementing a mobile application. I spent lots of time trying to figure out the basics of mobile. At the end of the day, I managed to implement the things we planned, but it took days. It was nice to have a similar part of the project (frontend) so that we were able to work common things out together like the user authentication. We -as the mobile team- also struggled with the creation of the APK.
<br>
I believe the next milestone will be easier because now most of us have an idea of what we are doing. But I also plan and wish to communicate more, and try to assign the tasks more equally so that everyone will have a similar amount of effort they put into the project.

***


### Ahmet Batuhan Canlı
#### Challenges I Encountered
***

### Fatih Demir
* I researched Django API with [Murat Can Kocakulak](https://github.com/cankocakulak) and [Bilge Kaan Güneyli](https://github.com/kaanguneyli) and initialized the backend part of the project, which can be seen at the [backend part](https://github.com/bounswe/bounswe2024group4/tree/main/backend) of the repo. [[#84]](https://github.com/bounswe/bounswe2024group4/issues/84)
* I set up the sign-up part of backend. [[#98]](https://github.com/bounswe/bounswe2024group4/issues/98)
* I created the dockerfiles of [backend](https://github.com/bounswe/bounswe2024group4/blob/main/backend/Dockerfile), database and the [dockercompose](https://github.com/bounswe/bounswe2024group4/blob/main/docker-compose.yaml) file of the application. [[#123]](https://github.com/bounswe/bounswe2024group4/issues/123), [[#138]](https://github.com/bounswe/bounswe2024group4/issues/138), [[#173]](https://github.com/bounswe/bounswe2024group4/issues/173)
* I helped [Berat Yılmaz](https://github.com/https://github.com/berat-yilmaz) in making the deployment. [[#176]](https://github.com/bounswe/bounswe2024group4/issues/176)
#### Challenges I Encountered
***

### Bilge Kaan Güneyli 
#### Challenges I Encountered
***

### Murat Can Kocakulak 
#### Challenges I Encountered
***

### Talha Ordukaya
#### Challenges I Encountered
***

### Nurullah Uçan   
#### Challenges I Encountered
***

### Ceyhun Sonyürek
#### Challenges I Encountered
***

### Berat Yılmaz 
#### Challenges I Encountered
***
