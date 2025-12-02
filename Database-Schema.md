# Database Schema

---

## Purpose
Detail the structure of the Firestore database used in ReelRanker.

ReelRanker uses **Cloud Firestore** as its primary data store. The database is centered around four core collections:

- `user_account` – profile and identity
- `reviews` – user-generated movie/show reviews
- `friends` – friend-request relationships
- `follows` – follower/following relationships

These collections are designed to support social features (feed, followers, friends) and review-centric workflows.

---

## Database Diagram (Mermaid)

```mermaid
erDiagram
    USER_ACCOUNT {
      string id
      string email
      string name
      string username
      string bio
      timestamp created_time
    }

    REVIEW {
      string title
      number rating
      string poster
      string details
      timestamp created_time
      reference user
    }

    FRIEND {
      reference sender_id
      reference receiver_id
      string status
    }

    FOLLOW {
      reference followerRef
      reference followedRef
    }

    USER_ACCOUNT ||--o{ REVIEW : "writes"
    USER_ACCOUNT ||--o{ FRIEND : "as sender/receiver"
    USER_ACCOUNT ||--o{ FOLLOW : "follows / is followed"
```

---

## Collections and Documents

### `user_account` Collection
Holds all profile-level data for each authenticated user.  
Each document corresponds to one user and is typically keyed by the Firebase Auth UID.

**Document Structure:**
- Stores identity and profile metadata.
- Used for linking reviews, social relationships, and display within the app.

---

### `reviews` Collection
Stores every review created by users for movies or TV shows.

**Document Structure:**
- Includes TMDB-derived metadata (title, poster, details).
- Contains rating and review content.
- Linked to the user via a Firestore reference.

---

### `friends` Collection
Represents mutual friend relationships using a **request → accept/deny** workflow.

**Document Structure:**
- Records the sender, receiver, and current status.
- Used to determine which users appear in friend lists and feed filtering.

---

### `follows` Collection
Models **unidirectional follow relationships**, similar to Twitter or Instagram.

**Document Structure:**
- Stores the follower and followed references.
- Used to populate follower/following lists and feed queries.

---
