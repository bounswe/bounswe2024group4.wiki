# Post
## Create a Post

```mermaid

sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>+UserInterface: createPost(content, image)
  UserInterface->>Database: post(username, content, image)

  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: Post created successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end

```

## Like a Post

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: likePost(post_id)
    UserInterface->>+ Database: likePost(user_id, post_id)
    alt Success
       Database-->>UserInterface: <OK, post_likes>
       UserInterface-->> User: updatePostLikes(post_id, updated_likes)     
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

## Remove Like from a Post

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: removeLikePost(post_id)
    UserInterface->>+ Database: likePost(username, post_id)
    alt Success
       Database-->>UserInterface: <OK, post_likes>
       UserInterface-->> User: updatePostLikes(post_id, updated_likes)     
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

## Bookmark a Post

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: BookmarkPost(post_id)
    UserInterface->>+ Database: bookmarkPost(user_id, post_id)
    alt Success
       Database-->>UserInterface: <OK, post_bookmarked>
       UserInterface-->> User: Post bookmarked successfully.  
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

## Remove Bookmark from a Post

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: RemoveBookmarkPost(post_id)
    UserInterface->>+ Database: removeBookmarkPost(user_id, post_id)
    alt Success
       Database-->>UserInterface: <OK, post_bookmark_deleted>
       UserInterface-->> User: Post unbookmarked successfully.  
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

## View a Post (with its Comments)

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: viewPost(post_id)
    UserInterface->>+ Database: viewPost(post_id)
    alt Success
       Database-->>UserInterface: <OK, post, comments>
       UserInterface-->> User: displayPost(post)
       UserInterface-->> User: displayComments(comments)     
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

# Comment
## Create a Comment

```mermaid
sequenceDiagram
    actor U as User
    U->>+UserInterface: comment(post_id, message)
    UserInterface->>+ Database: saveComment(username, post_id, message)
    alt Success
       Database-->>UserInterface: <OK, comments>
       UserInterface-->> U: displayComments(comments)     
    else Error
        Database-->>UserInterface: <ERR_CODE, comments>
        UserInterface-->> U: displayCommentsWithErr(ERR_CODE, comments)
    end
```

# Feed

## View Following Feed
```mermaid
sequenceDiagram
    actor User
    User->>+FeedController: viewFollowingFeed(username)
    FeedController->>+Database: getFollowingFeed(username)
    Database-->>FeedController: followingFeed
    alt Success
        FeedController-->>User: displayFollowingFeed(followingFeed)
    else Error
        FeedController-->>User: displayErrorMessage("Error retrieving following feed")
    end

```

# Search
## Search a Query with Filters

```mermaid

sequenceDiagram
    actor User
    User->>+Search: search(query, filters)
    Search->>Wikidata API: search(query)
    Search->>Database: search(query)
    alt Success
        Database-->>Search: <OK, results>
        alt results.tag is entry
            Search-->>User : entry
        else results.tag is username
            Search-->>User : username
        end
    else Fail
        Database-->>Search: <ERR_CODE, results>
        Search-->>User : ERR_CODE
    end
    alt Success
        Wikidata API-->>Search: <OK, results>
        alt results.tag is team
            Search-->>User : team page
        else results.tag is player
            Search-->>User : player page
        end
    else
        Wikidata API-->>Search: <ERR_CODE, results>
        Search-->>User: ERR_CODE
    end
```

# User Interactions
## View Profiles

```mermaid
sequenceDiagram
    actor U as User
    U->>+UserInterface: getOtherProfile(username)
    UserInterface->>Database: getUsername(username)
    Database-->> UserInterface: username
    UserInterface->>Database: getProfilePicture(username)
    Database-->> UserInterface: profilePicture
    UserInterface->>Database: getBio(userID)
    Database-->> UserInterface: bio
    UserInterface->>Database: getFollowerCount(username)
    Database-->> UserInterface: followerCount
    UserInterface-->>U: displayOtherProfile(profileInformation)
    alt allowed to view
        UserInterface->>Database: getPosts(username)
        Database-->> UserInterface: <OK, posts>
        UserInterface-->>U: displayPosts(posts)
    else not allowed
        Database-->> UserInterface: <ERR_CODE>
        UserInterface-->>U: <ERR_CODE, disallowanceMessage>
    end
```

## Follow Other Users

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: followUser(username)
    UserInterface->>+ Database: followUser(username)
    alt Success
       Database-->>UserInterface: <OK, follower_count>
       UserInterface-->> User: updateFollowers(username, updated_follower_count)
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

# Account
## View Own Profile
```mermaid
    sequenceDiagram
    actor U as User
    
    U->>+Profile: getProfile(userID)
    Profile->>Database: getUsername(userID)
    Database-->> Profile: username
    Profile->>Database: getEmailAddress(userID)
    Database-->> Profile: emailAddress
    Profile->>Database: getProfilePicture(userID)
    Database-->> Profile: profilePicture
    Profile->>Database: getBio(userID)
    Database-->> Profile: bio
    Profile-->>U: displayProfile(profileInformation)
