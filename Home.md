# SaleCheck: Documentation

---

SaleCheck is a system for tracking products and managing users, built on Firebase and designed for extensibility and automation.  
This documentation provides an overview of the system architecture, API flows, infrastructure, and development tools.

---


## Table of Contents
### Architecture
- [CRUD Documentation](pages/architecture/CRUD.md)
  - [Auth](pages/architecture/CRUD.md#Auth)
  - [Products](pages/architecture/CRUD.md#Products)

### Infrastructure
- [CI/CD Overview](pages/infrastructure/CICD.md)

### Development Tools
- [Firebase Emulator](pages/dev-tools/FirebaseEmulator.md)

---

## System Overview

SaleCheck is built around two main flows: **User Management** and **Product Management**.  
The diagrams below illustrate how the frontend, backend API, Firebase Auth, Firestore, and Storage interact for both users and products.

- **User Management** handles user creation, updates, and deletion via the backend API and Firebase Auth. Automatic triggers keep Firestore user documents and Storage avatars in sync.  
  See [Auth documentation](pages/architecture/CRUD.md#Auth) for details.

- **Product Management** allows users to create, read, update, and delete products they want to track. Product data is stored in Firestore, and associated images are managed in Storage.  
  See [Products documentation](pages/architecture/CRUD.md#Products) for more.

For a deeper dive into the API endpoints and data flows, refer to the [CRUD Documentation](pages/architecture/CRUD.md).

---

```mermaid
flowchart TD
  %% Product CRUD
  subgraph Product Management
    A2[Frontend] -- POST /createProductToCheck --> B2[Backend API]
    B2 -- Add to Firestore --> C2[Firestore productsToCheck]
    A2 -- GET /getProductToCheck --> B2
    B2 -- Fetch from Firestore --> C2
    A2 -- PATCH /updateProductToCheck --> B2
    B2 -- Update in Firestore --> C2
    A2 -- DELETE /deleteProductToCheck --> B2
    B2 -- Delete from Firestore & Storage --> C2
    B2 -- Delete Product Images --> G2[Storage productImages/productId/]
  end
```
```mermaid
flowchart TD
  %% User Authentication & Sync
  subgraph User Management
    A1[Frontend] -- POST /createUser --> B1[Backend API]
    B1 -- Create in Firebase Auth --> C1[Firebase Auth]
    C1 -- onCreate Trigger --> D1[copyUserObjectToFirestore Cloud Function]
    D1 -- Create/Update Firestore Document --> E1[Firestore users/uid]
    A1 -- GET /getUser --> B1
    B1 -- Fetch from Firebase Auth --> C1
    A1 -- PATCH /updateUser --> B1
    B1 -- Update in Firebase Auth --> C1
    A1 -- DELETE /deleteUser --> B1
    B1 -- Delete from Firebase Auth --> C1
    C1 -- onDelete Trigger --> F1[deleteUserObjectFromFirestore Cloud Function]
    F1 -- Delete Firestore Document & Storage Files --> E1
    F1 -- Delete Avatar Files --> G1[Storage users/avatar/uid/]
  end
```