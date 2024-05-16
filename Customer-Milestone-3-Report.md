##  Executive Summary

### Summary of project and overall status

Our NBA Forum project is a platform where basketball enthusiasts can connect and discuss their favorite teams and players. Users can sign up with an email and password, create unique usernames, and log in securely. They can customize their profiles, control privacy settings, follow other users and interact with posts by liking, bookmarking, commenting, and sharing. Guests who do not have an account on the platform can also display posts, team and player pages. The platform's main page displays the latest posts to view personalized feeds and has options to view popular content for the day. Team and player pages provide detailed information fetched from Wikidata API. Users can search for these team and player pages, profiles, posts or similar contents using advanced filters. Posts support text, images, and videos, with automatic redirection to relevant information pages. Each user has a profile page displaying their information and posts. The platform supports both web and Android interfaces with compatibility across browsers and devices.

From the first milestone deadline until now, we updated requirements for project according to feedback, added diagrams to describe the basic structure of implementation and connections of the applications with users and implemented project partially to achieve some features. Currently, no guest services are provided but users can sign up with authentication and their registration data can be inserted into database. So, users can sign in and display a simple main page that will be developed later. In addition to registration, login and demo feed features, users can search team and player pages that contain information retrieved from Wikidata with a search bar on the navigation bar above the web page or an another search page in the mobile application. Finally we dockerized frontend, backend and mobile parts of the project and deployed the application.


### Description of the basic functionality with scenarios


### List the status of deliverables and URLs

| Deliverable | Status     | Due Date   | Related Link |
|-------------|-------------|-------------|------------|
| Repo | Delivered on time | 30 Apr 2024 at 22:00 | [Class Diagram](https://github.com/bounswe/bounswe2024group4/wiki/Class-Diagram) |
| Release Tag | Delivered on time | 17 May 2024 at 22:00 | [Use Case Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Use-Case-Diagrams) |
| Application Deployed using Docker, | Delivered on time | 30 Apr 2024 at 22:00 | [Sequence Diagrams](https://github.com/bounswe/bounswe2024group4/wiki/Sequence-Diagrams) |
| APK file for Mobile Application | Delivered on time | 30 Apr 2024 at 22:00 |[Github Roadmap](https://github.com/orgs/bounswe/projects/47/views/4)|
| Documented API, | Delivered on time | 17 May 2024 at 22:00 | [RAM](https://github.com/bounswe/bounswe2024group4/wiki/Milestone2-%E2%80%90-RAM)|
| Final SRS | Delivered on time | 17 May 2024 at 22:00 | [Release 0.1](https://github.com/bounswe/bounswe2024group4/releases/tag/Group4-Practice-App-Release-v0.1) |
| Final Design Diagrams | On progress | 17 May 2024 at 22:00 | [Milestone Report](https://github.com/bounswe/bounswe2024group4/wiki/Customer-Milestone-2-Report) |
| Project Plan (including RAM) |-------------|-------------|------------|
| Meeting Notes |-------------|-------------|------------|


### Instructions for building and deploying the application using Docker

### Information to test our application

### Lessons learned from the evaluation of tools and Processes used for team management

#### Django
In terms of backend, Django was very useful for us. Its helper properties helped us so much while implementing the signup and login functions and connections to the database. However, learning the file structure from scratch was challenging because there were too many files and the naming convention was not very intuitive. We learned that most of the time, we do not have to implement everything, especially for complicated thing there is always a library

#### Zoom, Discord and Whatsapp
In the implementation part of this milestone, we had to be strictly synced we our team members. Therefore, we had to be able to communicate to others instantly. WhatsApp groups were very useful in this manner. We created groups for each team and also added representatives from other teams to ensure the communication between teams. WhatsApp was sufficient for most of the communication about implementation since we were not making decisions just implementing them.
Zoom and Discord were used for team meeting like the previous milestone. Also, Discord was helpful when more than on people had to work on the same thing together.

#### Github
Some people in our team were not very used to using Github in projects. In this implementation, we had to chance to learn how to maintain a project on Github in a comprehensive project. We sometimes had to learn new properties to not disrupt the code of others. We also used Github Roadmap to create our project plan, so we had to learn some specifications about it. In addition, we made use of issues to learn about where is our team in other parts of the project and what problems do our team have, we even solved a bug just thanks to a nicely documented issue and other people checking the issues page. As a result, we spent so much time on Github to keep our project on line and got very used to it.

### Challenges encountered and strategies
* **Planning the Database**: Figuring out how to set up the database and draw diagrams showing how data is connected was tricky.
* **Setting Up Software**: We needed to pick and install the right software so everything would work well together, especially the database.
* **Linking Frontend and Backend**: Making sure frontend and the backend part talk to each other smoothly was important.
* **Designing Process Flows**: We spent time deciding how to visually show the steps that data takes through our system using sequence diagrams.
* **Launching the Website**: Getting our project onto a server so people could actually use it involved several steps and was quite a process.
* **Writing Docker Files**: We had to write Docker files to make sure our project could run both on our computers and in the cloud without problems.
* **Creating the APK**: There were lots of problems which made us struggle a lot. We weren't able to test the APK on a physical device since we are not using Android phones. We used emulators but they acted different in terms of the OS. For example sometimes IOS simulator was working while Android was crashing. It isn't the best practice, but we tried and failed and tried and failed 😄 

## Contributions by Team Members
### Zeynep Buse Aydın

### Ahmet Batuhan Canlı

### Fatih Demir

### Bilge Kaan Güneyli 

### Murat Can Kocakulak 

### Talha Ordukaya

### Nurullah Uçan   

### Ceyhun Sonyürek

### Berat Yılmaz 
