# **Architecture**

---

### **Purpose**
Detail the structure and components of the app, both frontend and backend.

ReelRanker is built using a **serverless, client-centric architecture**. The FlutterFlow-generated Flutter app handles all UI, navigation, Firestore interactions, and external API calls. Firebase provides authentication and data storage, while TMDB and a custom AI API supply dynamic content and personalized recommendations.

---

```mermaid
flowchart LR

  subgraph Client["User Device"]
    U[End User]
  end

  subgraph App["FlutterFlow / Flutter App"]
    UI[UI Screens]
    NAV[Navigation & State]
    AF[API Calls & Firestore Ops]
  end

  subgraph Firebase["Firebase Backend"]
    AUTH[Auth]
    subgraph FS["Firestore"]
      UA[user_account]
      RV[reviews]
      FR[friends]
      FO[follows]
    end
  end

  subgraph APIs["External Services"]
    TMDB[(TMDB API)]
    AIAPI[(AI API - Cloud Run)]
  end

  U --> App
  App --> AUTH
  App --> FS
  App --> TMDB
  App --> AIAPI
```

---

### **Frontend Architecture**

The frontend is developed entirely in **FlutterFlow**, producing a Flutter application that manages:

- **UI & Screens:**  
  Search, feed, profiles, review creation, friends, follows, and settings screens.

- **Navigation & State Management:**  
  FlutterFlow’s internal routing and state system with real-time Firestore listeners for feeds and profiles.

- **API Integrations:**  
  - **TMDB API** for movie/show search results and metadata population.  
  - **AI Recommendation API** (`https://myai-vsgdfespwq-uc.a.run.app`) hosted on Google Cloud Run for personalized discovery.  
  Both APIs are called **directly from the client** using FlutterFlow’s API call tools.

- **Firestore Operations:**  
  CRUD operations for:
  - `user_account`  
  - `reviews`  
  - `friends`  
  - `follows`  

The frontend orchestrates all logic, including data display, search flows, review submission, and friend-system interactions.

---

### **Backend Architecture**

ReelRanker relies on a **serverless backend**, with Firebase as the foundational platform:

#### **Firebase Services**
- **Firebase Auth:**  
  Manages user authentication, registration, and secure session handling.

- **Firestore Database:**  
  Stores all persistent app data using four main schemas:  
  - **user_account:** email, name, username, bio, created_time  
  - **reviews:** title, rating, poster, details, created_time, user reference  
  - **friends:** sender_id, receiver_id, status  
  - **follows:** followerRef, followedRef  

Firestore's real-time listeners allow the feed, friend lists, and user profiles to update instantly.

#### **Third-Party Services**
- **TMDB API:**  
  Provides authoritative movie and show information used when creating reviews or browsing titles.

- **AI Recommendation API (Cloud Run):**  
  The URL structure indicates a **Google Cloud Run containerized AI service**.  
  It generates intelligent recommendations and supports an enhanced AI-powered search experience.

There is **no traditional backend server**; the app depends on Firebase’s security rules, Firestore, external APIs, and client-side logic to deliver all functionality.

---