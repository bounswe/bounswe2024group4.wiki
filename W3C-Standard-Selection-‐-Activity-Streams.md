# What is Activity Streams Standard for?
W3C Activity Streams is a standard format developed by the World Wide Web Consortium (W3C) to represent social activities and interactions on the web in a structured, consistent way. Essentially, it provides a way to define and share information about actions taken by users in a way that can be easily understood and utilized by various systems.

The purpose of Activity Streams is to make it easy to share and track actions across different applications and platforms in a standardized way. It is particularly useful for systems with user-generated content, interactions, and real-time updates, allowing different systems to interpret and display user actions consistently.

# Its Benefits:

**1. Interoperability Across Platforms:** Allows different platforms to share and understand user activities, useful for decentralized networks.

**2. Standardization and Consistency:** Provides a common structure for representing activities, reducing custom development work and ensuring uniformity.

**3. Easier Integration and Aggregation:** Simplifies combining activities from multiple sources into unified feeds or dashboards.

**4. Improved User Experience:** Enables engaging, real-time feeds that keep users informed and encourage interaction.

**5. Facilitates Personalization:** Helps platforms tailor content based on user interests, making feeds more relevant.

**6. Transparency and Accountability in Collaborative Environments:** Shows team activities in real-time, improving collaboration and communication in work tools.

**7. Enhanced Data Portability:** Supports user rights by allowing activity data to be transferred between services.

**8. Analytics and Insights:** Enables tracking of user behavior to gain insights and improve platform features.

**9. Evidence of Activity:** Activity Streams offer a chronological record of user actions, including timestamps and activity details, which can serve as evidence in legal disputes.


# The Requirements of Activity Streams
# How will Activity Streams be enforced in practice in our project?
We will keep track of the following activities:
## Profile View
- Why?: We are aiming to inform users how popular they are among the community via notifying them how many people viewed their profile in some period of time.
```javascript
{
 "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Sally viewed Buse profile.",
  "type": "View",
  "actor": {
    "type": "Person",
    "name": "Sally"
  },
  "object": {
    "type": "Person",
    "name": "Buse"
  },
  "published": "2024-10-10T23:00:00Z"
}
```
## Rating
## Post Deletion
## Comment Deletion
## Meal Bookmarking
## Comment Bookmarking
## Follow