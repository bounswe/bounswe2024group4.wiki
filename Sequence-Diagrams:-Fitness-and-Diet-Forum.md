# Creation Actions
## Create a Post

```mermaid

sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>+UserInterface: createPost(content)
  UserInterface->>Database: post(username, content)

  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: <successMessage>
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end
```
## Create a Diet Program Meal
```mermaid

sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>+UserInterface: createMeal(foods)
  UserInterface->>Database: meal(username, foods)

  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: <successMessage>
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end
```

## Create an Exercise Program
```mermaid

sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>+UserInterface: createExercise(exercises)
  UserInterface->>Database: meal(username, exercises)

  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: <successMessage>
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end
```

## Create Food
!!! not finished yet !!!
```mermaid

sequenceDiagram
  actor User
  participant UserInterface
  participant Database
  participant WikidataAPI
  participant Edamam Nutrition API

  User->>+UserInterface: createFood(foodName)
  UserInterface->>+Database: getFood(foodName)
  alt Failure
    Database-->>UserInterface: <ERR_CODE, errorMessage>.
    UserInterface->>WikidataAPI: requestFood(foodName)
    alt Failure
      UserInterface-->>User: <ERR_CODE, foodNotFoundMessage>
      User->>UserInterface: uploadFoodPhoto(foodName, image)
      UserInterface->>Database: uploadFoodPhoto(foodName, image)
      alt Failure
        Database-->>UserInterface: <ERR_CODE, errorMessage>
        UserInterface-->>User: <errorMessage>
      else Success
        Database-->>UserInterface: <successMessage>
        UserInterface-->>User: <successMessage>
      end
    end
  end

```

## Create an Exercise Program


# User Interactions
## View Profiles


## Follow or Unfollow Other Users
```mermaid
sequenceDiagram
    actor User
    User->>+UserInterface: followUnfollowUser(username)
    UserInterface->>+ Database: followUnfollowUser(username)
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
    UserInterface->>Database: getFollowerCount(username)
    Database-->> UserInterface: followerCount
    UserInterface->>Database: getFollowedCount(username)
    Database-->> UserInterface: followedCount
    UserInterface->>Database: getFollowers(username)
    Database-->> UserInterface: followerCount
    UserInterface->>Database: getFollowedUsers(username)
    Database-->> UserInterface: followedUsers
    UserInterface->>Database: getPosts(username)
    Database-->> UserInterface: posts
    Profile-->>U: displayProfile(profileInformation)
```
Not done..

## Edit Profile