# CRUD Operations

## Table of Contents
- [CRUD Operations](#crud-operations)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [General CRUD Flow](#general-crud-flow)
  - [Authentication \& Authorization](#authentication--authorization)
  - [Firestore: User Sync (Triggers)](#firestore-user-sync-triggers)
    - [Copy User to Firestore on Create](#copy-user-to-firestore-on-create)
    - [Delete User from Firestore and Storage on Delete](#delete-user-from-firestore-and-storage-on-delete)
  - [Firestore: Products](#firestore-products)
    - [Creating](#creating)
    - [Reading](#reading)
    - [Updating](#updating)
    - [Deleting](#deleting)

## Introduction
This document describes the CRUD operations and data flow for the `sale-check` project, focusing on Firestore and user/product management.

## General CRUD Flow
CRUD operations in `sale-check` follow a RESTful API pattern:
1. **Create**: POST request to create a new resource.
2. **Read**: GET request to retrieve resource(s).
3. **Update**: PUT or PATCH request to modify a resource.
4. **Delete**: DELETE request to remove a resource.

All operations require authentication and authorization. The frontend communicates with the backend API, which manages data persistence and business logic.
```mermaid
flowchart TD
  subgraph Product CRUD
    H[Frontend] -- POST /createProductToCheck --> I[Backend API]
    I -- Add to Firestore --> J[productsToCheck Collection]
    H -- GET /getProductToCheck --> I
    I -- Fetch from Firestore --> J
    H -- PATCH /updateProductToCheck --> I
    I -- Update in Firestore --> J
    H -- DELETE /deleteProductToCheck --> I
    I -- Delete from Firestore & Storage --> J
  end
```
```mermaid
flowchart TD
  subgraph User Sync
    A[User Created in Firebase Auth] -- onCreate Trigger --> B[copyUserObjectToFirestore Cloud Function]
    B --> C[Firestore users/uid Document Created/Updated]
    D[User Deleted in Firebase Auth] -- onDelete Trigger --> E[deleteUserObjectFromFirestore Cloud Function]
    E --> F[Firestore users/uid Document Deleted]
    E --> G[Storage users/avatar/uid/ Files Deleted]
  end
```

## Authentication & Authorization
All endpoints require the user to be authenticated. Authorization checks ensure users can only access or modify their own resources.

---

## Firestore: User Sync (Triggers)
Automatic synchronization of user data between Firebase Auth and Firestore via Cloud Functions triggers. Updates the `users` collection in Firestore.

### Copy User to Firestore on Create
- **Trigger:** `functions.auth.user().onCreate`
- **Cloud Function:** `copyUserObjectToFirestore`
- **Flow:**
  1. When a new user is created in Firebase Auth, the `copyUserObjectToFirestore` trigger copies user data to the Firestore `users` collection.
  2. The document is created at `users/{uid}` and includes fields such as:
     - `uid`, `email`, `displayName`, `photoURL`, `phoneNumber`, `emailVerified`, `disabled`
     - Timestamps: `createdOn`, `lastUpdated`
     - Optional fields like `firstName` and `lastName` are included if present, otherwise set to `null`.
  3. The function ensures all expected fields are present in the Firestore document, setting missing optional fields to `null` for consistency.
  4. Errors during the copy process are logged, but do not prevent user creation in Auth.

- **Purpose:**  
  This ensures that every authenticated user has a corresponding Firestore document, enabling richer user data management, querying, and integration with other Firestore-based features.

### Delete User from Firestore and Storage on Delete
- **Trigger:** `functions.auth.user().onDelete`
- **Cloud Function:** `deleteUserObjectFromFirestore`
- **Flow:**
  1. When a user is deleted from Firebase Auth, the `deleteUserObjectFromFirestore` trigger deletes the corresponding document from the Firestore `users` collection at `users/{uid}`.
  2. The trigger also deletes any user avatar files from Firebase Storage at `users/avatar/{uid}/`, removing all files under that prefix.
  3. The function handles cases where the Firestore document or avatar files do not exist gracefully, logging any errors but not failing the deletion process.
  4. All deletions are performed asynchronously and errors are logged for monitoring.

- **Purpose:**  
  This process ensures that when a user is removed from the system, all related personal data and files are also cleaned up, supporting privacy and data minimization requirements.

---

## Firestore: Products

CRUD operations for products tracked by users, stored in the `productsToCheck` collection.

### Creating
- **Endpoint:** `POST /createProductToCheck`
- **Request:**  
  - Content-Type: `application/json`
  - Body: `{ data: { productName, expectedPrice, expectedPriceCurrency, url, emailNotification, cssSelector, user } }`
- **Flow:**  
  1. Frontend sends POST request with product data.
  2. Backend validates required fields and filters out disallowed keys.
  3. Backend adds product to Firestore collection `productsToCheck` with timestamps.
  4. Returns 201 with document ID.

### Reading
- **Endpoint:** `GET /getProductToCheck`
- **Request:**  
  - Query: `?id=<product-id>`
- **Flow:**  
  1. Frontend sends GET request with product ID.
  2. Backend fetches product document from Firestore.
  3. Returns 200 with product data, or 404 if not found.

### Updating
- **Endpoint:** `PATCH /updateProductToCheck`
- **Request:**  
  - Content-Type: `application/json`
  - Body: `{ data: { id, updateData } }`
- **Flow:**  
  1. Frontend sends PATCH request with product ID and fields to update.
  2. Backend validates ID, filters update fields, and updates Firestore document.
  3. Updates `lastUpdated` timestamp.
  4. Returns 200 on success, or 404 if not found.

### Deleting
- **Endpoint:** `DELETE /deleteProductToCheck`
- **Request:**  
  - Content-Type: `application/json`
  - Body: `{ data: { id } }`
- **Flow:**  
  1. Frontend sends DELETE request with product ID.
  2. Backend deletes product document from Firestore and associated files from Storage.
  3. Returns 200 on success, or 404 if not found.