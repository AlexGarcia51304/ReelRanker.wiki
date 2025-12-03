# Backend Services

---

## Purpose
Detail the configuration and usage of the backend services integrated into ReelRanker, including authentication, database security, analytics, A/B testing, remote configuration, and supporting Firebase services.

---

## Authentication

ReelRanker uses **Firebase Authentication** with the **Email/Password** provider as its only login method.

### Configuration
- **Provider Enabled:** Email/Password  
- **User Data Storage:**  
  - Auth-managed credentials  
  - Additional profile details stored in Firestore (`user_account` collection)

### Usage
- Controls access to protected Firestore documents  
- Determines the active user session for review creation, friend relationships, and follower/following logic  
- Integrates directly with FlutterFlow’s authentication widgets (Login, Signup, Forgot Password, etc.)

### Custom Logic or Integrations
- No federated providers (Google, Facebook, etc.)  
- No multi-factor authentication  
- No custom authentication extensions at this time

---

## Cloud Functions

ReelRanker currently uses **no Firebase Cloud Functions**.

### Summary
- All external API calls (TMDB, AI Recommendation API) are made **directly from the FlutterFlow client**  
- No server-side processing, triggers, or backend logic exists at this time  
- This keeps the architecture fully serverless and client-driven

### Recommendation for Future Enhancements
Cloud Functions may be useful for:
- Securing API keys (e.g., proxying TMDB or AI API through a backend)  
- Aggregating analytics events  
- Automatically moderating user-generated content  
- Notification triggers when adding Firebase Messaging

---

## Database Security

ReelRanker uses **default Firebase security rules**, meaning:

- **Authenticated users** are allowed to read/write to Firestore  
- **Unauthenticated users** have no access  
- No additional fine-grained rule layers (e.g., document ownership checks) are currently in place

### How These Rules Are Set
- Managed in the Firebase Console under:  
  **Build → Firestore Database → Rules**

### Recommendation for Future Hardening
To strengthen data security:
- Restrict writes in `reviews` so users can only modify their own documents  
- Restrict reads/writes in `friends` and `follows` to only relevant users  
- Consider validating expected field types in rules  

---

## Metrics / Analytics

ReelRanker uses **Firebase Analytics**, integrated through FlutterFlow.

### Collected Metrics
Firebase automatically collects:
- Session starts  
- User engagement  
- Screen views (via FlutterFlow navigation)  
- Device and platform data  
- Retention metrics  

Optional custom events can be added later for:
- Review creation  
- AI search usage  
- Friend/follow interactions  

### Analytics Dashboard
Metrics are viewed in Firebase under:  
**Analytics → Dashboard / Events / Conversions**

---

## A/B Testing

ReelRanker uses **Firebase A/B Testing** in combination with **Remote Config**.

### Current Usage
- A/B testing is conducted through:
  - **Firebase A/B Testing**
  - **Firebase Remote Config**

### Test Types (if applicable)
- UI label variations  
- Different onboarding text  
- Potential future experiments:  
  - Personalization of AI suggestions  
  - Review posting UX  
  - Feed ranking variations  

### Metrics Used
- Engagement time  
- Conversion events (e.g., posting a review)  
- Retention  
- Feature usage events  

---

## Remote Configuration

ReelRanker uses **Firebase Remote Config** to manage UI label values.

### Configuration Examples
- Update screen titles without redeploying the app  
- Control wording of onboarding prompts  
- Roll out updated messaging or special event text  

### Typical Use Cases
- A/B testing label variations  
- Quickly correcting text in production  
- Updating language used in the Feed, AI Search, or Review screens  

### Integration
- Remote Config values are fetched on startup through FlutterFlow  
- Local defaults are overridden when the Remote Config fetch succeeds

---

## Additional Firebase Services

### Firebase Storage
Used for storing:
- User profile images  
- Any additional media assets the app may accept in the future  

### Crashlytics
(Not used currently — excluded per user answers.)

### Performance Monitoring
(Not used currently — excluded per user answers.)

---

## Summary

ReelRanker’s backend infrastructure is intentionally lightweight and serverless, relying heavily on Firebase Authentication, Firestore, Firebase Analytics, Remote Config, and A/B Testing while keeping all business logic in the client. This provides a simple, scalable architecture suitable for mobile and web deployment.
