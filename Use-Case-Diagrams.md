# Overall System Use Case Diagram
```mermaid
flowchart TD
    A[User] --> B(Create Post)
    A[User] --> h(Comment on Post)
    A[User] --> i(Like Post)
    A[User] --> j(Follow User)
    A[User] --> k(Search Post)
    A[User] --> m(View Post)
    A[User] --> l(View Player/Team Page)

    G[Guest] --> m
    G[Guest] --> k
    G[Guest] --> l
    B -.->|extend| C[Edit Post]
    B -.->|extend| D[Delete Post]
    h -.->|extend| Edit_Comment[Edit Comment]
    h -.->|extend| del_Comment[Delete Comment]
    i -.->|extend|Unlike
```
    