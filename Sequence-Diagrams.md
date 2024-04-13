# Post
## Create a Post
## Delete a Post
## Like a Post
## View a Post (with its Comments)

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
## Like a Comment

# Feed
## View General Feed
## View Following Feed

# Search
## Search a Query
## Search with Filters

# User Interactions
## View Profiles
## Follow Other Users

# Account
## View Own Profile
## Edit Profile
