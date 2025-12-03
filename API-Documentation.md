# API Documentation

---

## Purpose
Document the Web APIs (TMDB and AI Recommendation API) used by ReelRanker, including endpoints, request methods, and data formats.  
ReelRanker currently **does not** use any custom backend cloud functions; all calls are made directly from the FlutterFlow client.

---

## API Endpoints

### 1. TMDB API (Movies / Shows)

Used for searching and retrieving metadata about movies and TV shows.  
ReelRanker only consumes a subset of the returned fields:

- `name`
- `title`
- `poster_path`
- `media_type`
- `release_date` (movies)
- `first_air_date` (shows)
- `id`

#### 1.1 Search (Multi-type Search)

- **Method:** `GET`  
- **URL:** `https://api.themoviedb.org/3/search/multi`  
- **Purpose:** Search for movies, TV shows, and people using a text query; ReelRanker uses the results to create reviews.

**Query Parameters (subset used by the app):**

| Name        | Type   | Required | Description                                   |
|-------------|--------|----------|-----------------------------------------------|
| `api_key`   | string | Yes      | TMDB API key.                                |
| `query`     | string | Yes      | Search text entered by the user.             |
| `page`      | int    | No       | Page number (default: 1).                    |
| `language`  | string | No       | Response language (e.g., `en-US`).           |
| `include_adult` | bool | No    | Whether to include adult content.            |

---

### 2. AI Recommendation API (Generic LLM)

Used for AI-powered search and recommendations based on user prompts and/or context from reviews.

- **Method:** `POST`  
- **URL:** `https://myai-vsgdfespwq-uc.a.run.app/` (root endpoint)  
- **Purpose:** Send a text prompt and receive a generated AI response, which is then parsed and displayed in the app.

**Notes:**

- Input is a **plain string** (handled through FlutterFlow + a custom function).
- Response is JSON; the app extracts a single string field from it (e.g., `response`).

---

## Request and Response Formats

### 1. TMDB Search: Request & Response

#### 1.1 Request (GET `/search/multi`)

- **Headers:**
  - `Accept: application/json`
- **Query Parameters:** see table above (`api_key`, `query`, etc.)
- **Body:** none (GET request).

#### 1.2 Response Format (Relevant Subset)

TMDB returns a large JSON object; ReelRanker uses only a subset.  
Example (simplified):

```json
{
  "page": 1,
  "total_results": 100,
  "total_pages": 5,
  "results": [
    {
      "id": 603,
      "media_type": "movie",
      "title": "The Matrix",
      "name": "The Matrix",
      "poster_path": "/f89U3ADr1oiB1s9GkdPOEpXUk5H.jpg",
      "release_date": "1999-03-30",
      "first_air_date": null
    }
  ]
}
```

## Authentication

### TMDB API

TMDB uses a **single API key** that is required for all requests.

- **Mechanism:** API key passed through the `api_key` query parameter  
- **Storage:** Managed within FlutterFlow’s API configuration  
- **Usage:** Automatically appended to every TMDB request made by the app  
- **Additional Notes:**  
  - No bearer tokens or extra headers are needed.  
  - All TMDB calls rely solely on the provided key.

---

### AI Recommendation API

The AI Recommendation API (`https://myai-vsgdfespwq-uc.a.run.app/`) currently uses **no authentication**.

- **Mechanism:** None  
- **Usage:** The app sends a POST request with a JSON object containing the user’s input string.  
- **Additional Notes:**  
  - This endpoint is treated as public.  
  - Authentication may be added later if the service expands or requires protection.

---

### Firebase Authentication (Internal User Auth)

Firebase Authentication is used **within the app** to identify users and secure Firestore access.

- **Purpose:**  
  - Protect Firestore reads and writes  
  - Identify which user is creating reviews, friends, and follow relationships  

- **Mechanism:**  
  - Firebase manages user sessions and provides the app with secure user IDs (`uid`).  

- **Notes:**  
  - Firebase authentication is **not** forwarded to TMDB or the AI API.  
  - All Firestore security is handled through Firebase Auth + Firestore rules.