# API Documentation for Session Management and Content Processing

This documentation explains how to use the provided API for managing sessions, saving drafts, processing content, and handling database operations. The API is built with Flask, SQL, and several auxiliary modules.

---

## **Endpoints**

### 1. **Retrieve All Sessions**
**Endpoint:** `/get_sessions`  
**Method:** `POST`

**Description:** Retrieves a list of all session IDs stored in the database.

**Response:**
```json
{
  "sessions": [
    {"id": "20231119"},
    {"id": "20231118"}
  ]
}
```

---

### 2. **Retrieve HTML Content for a Session**
**Endpoint:** `/get_html`  
**Method:** `POST`

**Description:** Retrieves the HTML content for a specified session.

**Request Body:**
```json
{
  "session_id": "20231119"
}
```

**Response:**
```json
{
  "success": true,
  "html_content": "<p>Draft content here</p>"
}
```

---

### 3. **Save Draft HTML**
**Endpoint:** `/save_draft`  
**Method:** `POST`

**Description:** Updates the HTML content of a session draft.

**Request Body:**
```json
{
  "session_id": "20231119",
  "html": "<p>Updated draft content</p>"
}
```

**Response:**
```json
{
  "success": "success"
}
```

---

### 4. **Create a New Session**
**Endpoint:** `/new_session`  
**Method:** `POST`

**Description:** Creates a new session with a unique session ID.

**Request Body:**
```json
{
  "session_id": "20231119"
}
```

**Response (Success):**
```json
{
  "content": "20231119"
}
```

**Response (Failure):**
```json
{
  "error": "session already exist"
}
```

---

### 5. **Edit a Session**
**Endpoint:** `/edit_session/<session_id>`  
**Method:** `GET`

**Description:** Loads the session data for editing. Redirects to the appropriate template based on the session state.

**Parameters:**
- `session_id` (string): The unique ID of the session.

**Response:** Renders either:
- `draft.html` for a draft state.
- `edit_session.html` for an active editing state.

---

### 6. **Process Draft Content**
**Endpoint:** `/process_draft`  
**Method:** `POST`

**Description:** Processes draft content, identifies locations, and updates the database.

**Request Body:**
```json
{
  "session_id": "20231119",
  "html": "<p>Content with locations and events</p>"
}
```

**Processing Steps:**
1. Validates `session_id` and `html` content.
2. Identifies locations using `quill_processing`.
3. Maps locations to database records or creates new entries using AI-based typo correction (`ai_check`).
4. Updates session state to indicate processing completion.

**Response:**
```json
{
  "session": "20231119"
}
```

---

### 7. **Home Page**
**Endpoint:** `/`  
**Method:** `GET`

**Description:** Renders the home page layout.

---

### 8. **Create a character in database**
**Endpoint:** `/db/new_character`  
**Method:** `POST`

**Description:** Creates a new `character` with a unique ID and also a `Foundry_tag`.

**Request Body:**
```json
{
    "name": "Othran StrongWill" # Not Null, must be foundry_name Case sensitive
    "classe": "paladin"
    "char_type": "player"
    "tag": "@JournalEntry[Othran StrongWill]{Othran}" # Not Null, must be @JournalEntry[foundry_name]{alias}
}
```

**Response (Success):**
```json
{
        "id": "character_id",
        "name": "name",
        "classe": "classe",
        "char_type": "char_type",
        "tag": "tag",
        "tag_id": "tag_id"
}
```

**Response (Failure):**
```json
{
  "error": "error message"
```

---
### 9. **Create a foundry_tag in database**
**Endpoint:** `/db/new_tag`  
**Method:** `POST`

**Description:** Creates a new `Foundry_tag` with a unique ID default to `location`.

**Request Body:**
```json
{
    "tag": "@JournalEntry[Othran StrongWill]{Othran}" # Not Null, must be @JournalEntry[foundry_name]{alias}
    "tag_type": "location, character, faction, item, ..."
}
```

**Response (Success):**
```json
{
        "id": "tag_id",
        "tag": "tag",
        "tag_type": "tag_type"
}
```

**Response (Failure):**
```json
{
  "error": "error message"
```

---

## **Key Modules and Functions**

### **1. `quill_processing`**
- Processes the HTML content into structured data for database storage.
- Example Output: A nested list of locations and events.

### **2. `ai_check`**
- Performs typo correction and location validation using AI.
- Example Input: `{"name": "Locatioon A"}`
- Example Output:
  ```json
  {
    "exist": false,
    "name": "Dynnegal",
    "foundry_tag": "@JournalEntry[Dynnegal]{Dynnegal}" # Foundry vtt ready journal tag
  }
  ```

---

## **Error Handling**

### **General Structure:**
Errors return JSON with `error` key and a description:
```json
{
  "error": "Descriptive error message"
}
```

### **Common Errors:**
1. **400 Bad Request:**
   - Missing `session_id` or `html` in `/process_draft`.
   - Example:
     ```json
     {
       "error": "Bad request: content or session_id cannot be null"
     }
     ```

2. **404 Record Not Found:**
   - When a session or location doesn't exist.

3. **500 Internal Server Error:**
   - Issues with database operations or external services.

---
