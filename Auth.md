## Firestore: Auth

This document describes the API endpoints for user management (authentication) using Firebase Auth. It covers creating, reading, updating, and deleting users.

---

> **Note:**  
> Whenever a user is created or deleted via Firebase Auth, an automatic **User Sync** process is triggered. This ensures that user data is kept in sync with Firestore, as described in the [Firestore.md User Sync section](./Firestore.md#firestore-user-sync-triggers).

```mermaid
flowchart TD
  subgraph User Management API
    A[Frontend] -- POST /createUser --> B[Backend API]
    B -- Create in Firebase Auth --> C[Firebase Auth]
    C -- onCreate Trigger --> D[copyUserObjectToFirestore Cloud Function]
    D -- Create/Update Firestore Document --> E[Firestore users/uid]
    A -- GET /getUser --> B
    B -- Fetch from Firebase Auth --> C
    A -- PATCH /updateUser --> B
    B -- Update in Firebase Auth --> C
    A -- DELETE /deleteUser --> B
    B -- Delete from Firebase Auth --> C
    C -- onDelete Trigger --> F[deleteUserObjectFromFirestore Cloud Function]
    F -- Delete Firestore Document & Storage Files --> E
  end
```

The diagram above shows how user management endpoints interact with Firebase Auth, and how the **User Sync** triggers (onCreate/onDelete) ensure Firestore stays consistent with Auth.

---

### Creating a User

- **Endpoint:** `POST /createUser`
- **Request:**  
  - Content-Type: `application/json`
  - Body: `{ data: { email, password, [displayName], [photoURL] } }`
- **Flow:**  
  1. Frontend sends POST request with user data.
  2. Backend validates and creates user in Firebase Auth.
  3. Returns 201 with user UID and auth object.

### Reading
- **Endpoint:** `GET /getUser`
- **Request:**  
  - Query: `?uid=<user-id>`
- **Flow:**  
  1. Frontend sends GET request with UID.
  2. Backend fetches user from Firebase Auth.
  3. Returns 200 with user data, or 404 if not found.

### Updating
- **Endpoint:** `PATCH /updateUser`
- **Request:**  
  - Content-Type: `application/json`
  - Body: `{ uid, updateData }`
- **Flow:**  
  1. Frontend sends PATCH request with UID and fields to update.
  2. Backend validates and updates user in Firebase Auth.
  3. Returns 200 with updated user data, or 404 if not found.

### Deleting
- **Endpoint:** `DELETE /deleteUser`
- **Request:**  
  - Content-Type: `application/json`
  - Body: `{ uid }`
- **Flow:**  
  1. Frontend sends DELETE request with UID.
  2. Backend deletes user from Firebase Auth.
  3. Returns 200 on success, or 404 if not found.