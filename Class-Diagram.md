```mermaid
classDiagram
    class User {
        +int ID
        +string email
        +string username
        +string password
    }
    class UserProfile {
        +string profilePicture
        +string bio
        +list Favorite Posts 

    }
    class Post {
        +int ID
        +string title
        +string content
        +string pictureURL
        +datetime timestamp
    }
    class Comment {
        +int ID
        +string content
        +datetime timestamp
    }
    class Like {
        +int ID
    }
    class TeamPage {
        +string teamName
        +string conference
        +string headCoach
        +string stadium
        +string location
    }
    class PlayerPage {
        +string playerName
        +string currentTeam
        +list teamsPlayedFor
        +string position
        +int jerseyNumber
        +float height
        +int age
        +string socialMediaAccount
    }
    class PostFeed {
        -- Aggregates posts
    }

    User "1" --> "1" UserProfile : has
    User "1" --> "*" Post : creates
    User "1" --> "*" Comment : writes
    User "1" --> "*" Like : gives
    Post "1" --> "*" Comment : includes
    Post "1" --> "*" Like : receives
    Comment "1" --> "*" Like : receives
    TeamPage "1" --> "*" PlayerPage : includes
    PlayerPage "*" --> "1" TeamPage : plays_for



```