# Post
## Create a Post

```mermaid

sequenceDiagram
  participant User
  participant UserInterface
  participant Database

  User->>UserInterface: createPost(title, content)
  UserInterface->>Database: Post(userID, title, content)

  alt Success
    Database->>UserInterface: Success.
    UserInterface->>User: Post created successfully.
  else Failure
    Database->>UserInterface: <ERR_CODE>
    UserInterface->>User: <ERR_CODE, errorMessage>
  end

```

## Delete a Post

```mermaid

sequenceDiagram
  participant User
  participant UserInterface
  participant Database

  User->>UserInterface: deletePost(postID)
  UserInterface->>Database: DeletePost(postID)

  alt Success
    Database->>UserInterface: Success.
    UserInterface->>User: Post deleted successfully.
  else Failure
    Database->>UserInterface: <ERR_CODE>
    UserInterface->>User: <ERR_CODE, errorMessage>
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
    U->>+ContentController: comment(post_id, message)
    ContentController->>+ Database: saveComment(post_id, message)
    alt Success
       Database-->>ContentController: <OK, comments>
       ContentController-->> U: displayComments(comments)     
    else Error
        Database-->>ContentController: <ERR_CODE, comments>
        ContentController-->> U: displayCommentsWithErr(ERR_CODE, comments)
    end
```

## Delete a Comment

```mermaid
sequenceDiagram
    actor U as User
    U->>+ContentController: deleteComment(post_id, comment_id)
    ContentController->>+ Database: deleteComment(post_id, comment_id)
    alt Success
       Database-->>ContentController: <OK>
       ContentController-->> U: displaySuccessMessage("Comment deleted successfully")     
    else Error
        Database-->>ContentController: <ERR_CODE>
        ContentController-->> U: displayErrorMessage("Error occurred while deleting comment")
    end
```

## Like a Comment
```mermaid
sequenceDiagram
    actor U as User
    U->>+ContentController: likeComment(post_id, comment_id)
    ContentController->>+ Database: likeComment(post_id, comment_id)
    alt Success
       Database-->>ContentController: <OK, updated_likes>
       ContentController-->> U: updateLikesCount(comment_id, updated_likes)     
    else Error
        Database-->>ContentController: <ERR_CODE>
        ContentController-->> U: displayErrorMessage("Error occurred while liking comment")
    end
```

# Feed
## View General Feed
```mermaid
sequenceDiagram
    actor User
    User->>+FeedController: viewGeneralFeed(userID)
    FeedController->>+Database: getGeneralFeed(userID)
    Database-->>FeedController: generalFeed
    alt Success
        FeedController-->>User: displayGeneralFeed(generalFeed)
    else Error
        FeedController-->>User: displayErrorMessage("Error retrieving general feed")
    end

```

## View Following Feed
```mermaid
sequenceDiagram
    actor User
    User->>+FeedController: viewFollowingFeed(userID)
    FeedController->>+Database: getFollowingFeed(userID)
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
    User->>Search: search(query, filters)
    Search->>Database: similaritySearch(query)
    Search->>Filters: apply(filters)
    Database->>Filters: filter(results)
    alt Success
        Filters-->>Search: <OK, results, tags> 
        alt tag is team
        Search-->>User : team page
        else tag is player
            Search-->>User : player page
        else tag is entry
            Search-->>User : entry
        end
    else Fail
        Filters-->>Search: <ERR_CODE, results, tags>
        Search-->>User : ERR_CODE
    end
```

# User Interactions
## View Profiles
## Follow Other Users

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
```
## Edit Profile
```mermaid
    sequenceDiagram
    actor U as User
    
    U->>+Profile: changeUsername(userID, newUsername)
    alt username is valid
       Profile->>Database: setUsername(userID, newUsername)
       alt success
          Database-->>Profile: <OK>
          Profile-->>U: <OK, successMessage>
       else
          Database-->>Profile: <ERR_CODE>
          Profile-->>U: <ERR_CODE, errorMessage>
       end
    else
       Profile-->>U: <ERR_CODE, invalidMessage>
    end

    U->>+Profile: changeEmailAddress(userID, newEmailAddress)
    alt email address is valid
       Profile->>Database: setEmailAddress(userID, newEmailAddress)
       alt success
          Database-->>Profile: <OK>
          Profile-->>U: <OK, successMessage>
       else
          Database-->>Profile: <ERR_CODE>
          Profile-->>U: <ERR_CODE, errorMessage>
       end
    else
       Profile-->>U: <ERR_CODE, invalidMessage>
    end

    U->>+Profile: changeProfilePicture(userID, newProfilePicture)
    alt profile picture is valid
       Profile->>Database: setProfilePicture(userID, newProfilePicture)
       alt success
          Database-->>Profile: <OK>
          Profile-->>U: <OK, successMessage>
       else
          Database-->>Profile: <ERR_CODE>
          Profile-->>U: <ERR_CODE, errorMessage>
       end
    else
       Profile-->>U: <ERR_CODE, invalidMessage>
    end

    U->>+Profile: changeBio(userID, newBio)
    alt bio is valid
       Profile->>Database: setBio(userID, newBio)
       alt success
          Database-->>Profile: <OK>
          Profile-->>U: <OK, successMessage>
       else
          Database-->>Profile: <ERR_CODE>
          Profile-->>U: <ERR_CODE, errorMessage>
       end
    else
       Profile-->>U: <ERR_CODE, invalidMessage>
    end

    U->>+Profile: changePassword(userID, newPassword)
    alt password is valid
       Profile->>Database: setPassword(userID, newPassword)
       alt success
          Database-->>Profile: <OK>
          Profile-->>U: <OK, successMessage>
       else
          Database-->>Profile: <ERR_CODE>
          Profile-->>U: <ERR_CODE, errorMessage>
       end
    else
       Profile-->>U: <ERR_CODE, invalidMessage>
    end
```