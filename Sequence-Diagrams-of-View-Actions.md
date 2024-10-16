## View a Post (with its Comments)
```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: viewPost(post_id)
    UserInterface->>+Database: fetchPost(post_id)
    alt Post Exists
       Database-->>UserInterface: post
       UserInterface->>Database: fetchComments(post_id)
       alt Comments Exist
           Database-->>UserInterface: comments
           UserInterface-->>User: displayPostWithComments(post, comments)
       else No Comments
           Database-->>UserInterface: <OK, []>
           UserInterface-->>User: displayPostWithNoComments(post)
       end
    else Post Does Not Exist
       Database-->>UserInterface: <ERR_CODE>
       UserInterface-->>User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

## View Following Feed
```mermaid
sequenceDiagram
    actor User
    User->>+FeedController: viewFollowingFeed(username)
    FeedController->>+Database: getFollowingFeed(username)
    alt Feed Exists
        Database-->>FeedController: followingFeed
        FeedController-->>User: displayFollowingFeed(followingFeed)
    else Feed Not Found
        Database-->>FeedController: <ERR_CODE>
        FeedController-->>User: displayErrorMessage(ERR_CODE, "Error retrieving following feed")
    end
```

## View Profiles
```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: viewProfile(profileUsername)
    UserInterface->>Database: fetchUserProfile(profileUsername)
    alt Profile Exists
        Database-->>UserInterface: profileData
        UserInterface->>Database: fetchUserPosts(profileUsername)
        Database-->>UserInterface: posts
        UserInterface->>Database: fetchFollowerCount(profileUsername)
        Database-->>UserInterface: followerCount
        UserInterface->>Database: fetchFollowedCount(profileUsername)
        Database-->>UserInterface: followedCount
        UserInterface->>Database: fetchExercisePrograms(profileUsername)
        Database-->>UserInterface: exercisePrograms
        UserInterface->>Database: fetchDietPrograms(profileUsername)
        Database-->>UserInterface: dietPrograms
        UserInterface-->>User: displayProfile(profileData, posts, followerCount, followedCount, exercisePrograms, dietPrograms)
    else Profile Not Found
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->>User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```