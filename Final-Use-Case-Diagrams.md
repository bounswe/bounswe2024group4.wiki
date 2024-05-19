# Overall System Use Case Diagram
```mermaid
flowchart TD
    A[Member] --> B(Create Post)
    A[Member] --> h(Comment on Post)
    A[Member] --> i(Like Post)
    A[Member] --> likecom(Like Comment)
    A[Member] --> j(Follow Member)
    
    A --> n(Bookmark a Post)
    A[Member] --> k(Search Post,Player,Team or Member)
    A[Member] --> m(View Post)
    A[Member] --> l(View Player/Team Page)
    
    

    G[Guest] --> m
    G[Guest] --> k
    G[Guest] --> l
    
    i -.->|extend|Unlike
    j -.->|extend|Unfollow
    n -.->|extend|Unbookmark
    
    likecom  -.->|extend|Unlike
```

# Membership System Use Case Diagram
```mermaid
flowchart TD
    A[member] -->B[Login]
    A[member] -->c[Logout]
    A[member] -->changepas[Change Password]
    A[member] -->changemail[Change Email]
    A[member] -->changeusname[Change Username]
    
    A[member] -->viewprofile[View Profile]
    viewprofile-.->|extend| editprof[Edit Profile]
    guest[guest] --> g[Register]
    g-.->|include| check2[Check password]
    g-.->|include| check3[Check username]

    B-.->|include| check[Check password and username/email]
```