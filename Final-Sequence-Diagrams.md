# Post
## Create a Post

```mermaid

sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>UserInterface: createPost(content, image)
  UserInterface->>Database: post(username, content, image)

  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: Post created successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end

```

## Like or Unlike a Post

```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: likePost(post_id)
    UserInterface->>+ Database: likePost(username, post_id)
    alt Success
       alt post_id not liked
           Database-->>UserInterface: <OK, post_likes>
           UserInterface-->> User: updatePostLikes(post_id, updated_likes)
       else post_id liked
           Database-->>UserInterface: <OK, post_unlikes>
           UserInterface-->> User: updatePostLikes(post_id, updated_likes)
    else Failure
        Database-->>UserInterface: <ERR_CODE>
        UserInterface-->> User: displayErrorMessage(ERR_CODE, errorMessage)
    end
```

# Search
## Search a Query with Filters

```mermaid

sequenceDiagram
    actor User
    User->>Search: search(query, filters)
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

