# Overall System Use Case Diagram
```mermaid
flowchart TD
    A[Member] --> B(Create Post)
    A[Member] --> h(Comment on Post)
    A[Member] --> i(Like Post)
    A[Member] --> likecom(Like Comment)
    A[Member] --> j(Follow Member)
    A[Member] --> block(Block Member)
    A[Member] --> k(Search Post)
    A[Member] --> m(View Post)
    A[Member] --> l(View Player/Team Page)
    

    G[Guest] --> m
    G[Guest] --> k
    G[Guest] --> l
    B -.->|extend| C[Edit Post]
    B -.->|extend| D[Delete Post]
    h -.->|extend| Edit_Comment[Edit Comment]
    h -.->|extend| del_Comment[Delete Comment]
    i -.->|extend|Unlike
    j -.->|extend|Unfollow
    block-.->|extend|Unblock
    likecom  -.->|extend|Unlike
```
    