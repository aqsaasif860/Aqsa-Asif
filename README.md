# HouseHub – Online Rental Management System

HouseHub is a secure, modern, production-ready Android application designed for renting properties in Pakistan. It is built using **Kotlin**, **Jetpack Compose (Material 3)**, **Hilt Dependency Injection**, and **Firebase** (Auth, Firestore, Storage, Cloud Messaging) following **MVVM + Clean Architecture** patterns.

---

## Architecture Design

The application follows **Clean Architecture** to ensure testability, scalability, and independence of UI and backend systems.

```mermaid
graph TD
    subgraph Presentation ["Presentation Layer (Jetpack Compose + ViewModels)"]
        UI[Screens & Views] --> VM[ViewModels]
    end
    subgraph Domain ["Domain Layer (Core Logic)"]
        VM --> UC[Use Cases]
        UC --> RepInt[Repository Interfaces]
        RepInt --> Ent[Domain Entities / Models]
    end
    subgraph Data ["Data Layer (Data Access)"]
        RepImpl[Repository Implementations] --> RepInt
        RepImpl --> DTO[Data Transfer Objects DTOs]
        RepImpl --> Firebase[Firebase Auth, Firestore, Storage]
        RepImpl --> Location[Google Places / Location Services]
    end
```

### Key Modules:
- **Domain Layer (`domain/`)**: Pure Kotlin. Contains business models (`User`, `Property`, `Message`), interface definitions for data retrieval, and Use Cases (`GetAiRecommendationsUseCase`, `LoginUseCase`).
- **Data Layer (`data/`)**: Implements Domain repository contracts, connects directly to Firebase Auth, Firestore, Storage, and Maps APIs, and includes serialization DTOs (`UserDto`, `PropertyDto`).
- **Presentation Layer (`presentation/`)**: Modern Jetpack Compose UI. Governs views, Material 3 slate/teal color themes, ViewModels tracking state flows, and Navigation graphs.

---

## Database Schema (ER Diagram)

Below is the Firestore Database Entity-Relationship layout. Firestore is structured with root collections and subcollections for messaging.

```mermaid
erDiagram
    Users {
        string userId PK
        string fullName
        string email
        string phone
        string cnic
        string profileImage
        string role "TENANT | LANDLORD | ADMIN"
        string city
        string verificationStatus "PENDING | APPROVED | REJECTED"
        long createdAt
        long lastLogin
    }
    Properties {
        string propertyId PK
        string ownerId FK "Users.userId"
        string title
        string description
        string city
        string area
        string address
        double latitude
        double longitude
        double monthlyRent
        string propertyType "HOUSE | APARTMENT | HOSTEL | ROOM | SHOP | OFFICE"
        int bedrooms
        int bathrooms
        boolean furnished
        array images
        long createdAt
        boolean approved
        string availabilityStatus "AVAILABLE | RENTED"
    }
    Favorites {
        string favoriteId PK "userId_propertyId"
        string userId FK "Users.userId"
        string propertyId FK "Properties.propertyId"
        long createdAt
    }
    Chats {
        string chatId PK
        array participantIds "List of userIds"
        string lastMessage
        long timestamp
        map unreadCount "Map userIds to ints"
        map typingStatus "Map userIds to booleans"
    }
    Messages {
        string messageId PK
        string chatId FK "Chats.chatId"
        string senderId FK "Users.userId"
        string receiverId FK "Users.userId"
        string text
        string image "URL to storage"
        long timestamp
        boolean readStatus
    }
    Reviews {
        string reviewId PK
        string reviewerId FK "Users.userId"
        string reviewerName
        string targetUserId FK "Users.userId"
        string propertyId FK "Properties.propertyId"
        double rating
        string reviewText
        long createdAt
    }
    VerificationRequests {
        string requestId PK "userId"
        string userId FK "Users.userId"
        string userFullName
        string frontCnicUrl "URL to storage"
        string backCnicUrl "URL to storage"
        string selfieUrl "URL to storage"
        string status "PENDING | APPROVED | REJECTED"
        long createdAt
        string rejectedReason
    }
    Reports {
        string reportId PK
        string reporterId FK "Users.userId"
        string targetPropertyId FK "Properties.propertyId"
        string targetPropertyTitle
        string reason
        string status "PENDING | RESOLVED"
        long createdAt
    }
    Notifications {
        string notificationId PK
        string userId FK "Users.userId"
        string title
        string body
        string type "MESSAGE | KYC_APPROVED | KYC_REJECTED | PROPERTY_APPROVED | REVIEW"
        long timestamp
        boolean read
    }

    Users ||--o{ Properties : owns
    Users ||--o{ Favorites : saves
    Users ||--o{ Chats : participates
    Chats ||--o{ Messages : contains
    Users ||--o{ Reviews : writes
    Users ||--|| VerificationRequests : submits
    Users ||--o{ Reports : flags
    Users ||--o{ Notifications : receives
```

---

## API & Client Use Cases

All core operations are encapsulated in business Use Cases:
1. **Authentication**: Uses Firebase Auth email/password signup and login. Sessions are checked automatically on startup (`checkSession`).
2. **CNIC Verification (KYC)**: Submits CNIC front/back scans and a camera selfie to Firebase Storage. Updates the user's status to `PENDING`. Admins approve/reject, triggering in-app status indicators.
3. **Property Listing**: Landlords can create and edit listings (images are uploaded to `/properties/` in Storage). Items are created with `approved = false` and appear in the admin approval queue before showing on the tenant feed.
4. **Google Maps Search**: Feeds LatLng coordinates into `GoogleMap` marker overlays. Clicking a pin pans the map and focuses the listing card.
5. **Real-time Chat**: Connects participants through Firestore document snapshots. Updates typing flags reactively on text change. Marks read indicators via batch updates.
6. **AI Recommendations**: Evaluates user preferred properties based on their saves (calculating preferred budget, bedroom count, property type, and locations), weights all active listings accordingly, and returns the top 10 ranked results.

---

## Deployment & Setup Guide

To compile and launch the application:

### Step 1: Firebase Project Configuration
1. Open the [Firebase Console](https://console.firebase.google.com/) and register a new Android App using package `com.example.househub`.
2. Download `google-services.json` and place it in the `app/` folder (already done in this workspace).
3. Enable **Authentication** (Email/Password & Google Sign-In providers).
4. Enable **Cloud Firestore** in test or production mode.
5. Enable **Cloud Storage** bucket rules for media.

### Step 2: Google Maps API Integration
1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and enable the **Maps SDK for Android** and **Places API**.
2. Create an API Key and restrict it to your Android package signature.
3. Add the key in your local machine's `local.properties` file:
   ```properties
   MAPS_API_KEY=AIzaSyYourGoogleMapsApiKeyHere
   ```

### Step 3: Deploy Firestore Security Rules
1. Copy the contents of [firestore.rules](file:///c:/Users/asim.amin/AndroidStudioProjects/HouseHub2.0/firestore.rules) into your Firebase console or deploy it using Firebase CLI:
   ```bash
   firebase deploy --only firestore:rules
   ```

### Step 4: Deploy Firestore Indexes
1. Run the deployment using Firebase CLI:
   ```bash
   firebase deploy --only firestore:indexes
   ```
   *(Or wait for Firestore to prompt you to create composite indexes via links in the Logcat if query exceptions occur).*

### Step 5: Build and Run
1. Sync project with Gradle.
2. Compile and run the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```

---

## Troubleshooting Common Issues

### 1. Map Showing Blank / Grid Lines Only
If you open the Map tab and see a blank white screen, grid lines, or a notice about authorization failure:
* **Enable the API**: Ensure **Maps SDK for Android** is enabled inside your specific Google Cloud Project.
* **API Key Configuration**: Double check that `MAPS_API_KEY` is defined in `local.properties` in your project root:
  ```properties
  MAPS_API_KEY=AIzaSy...YourKey...
  ```
* **Keystore Restrictions**: If you restricted your API key by SHA-1 fingerprint in the Google Cloud Console, make sure you've added your debug keystore fingerprint (`debug.keystore`). Run this command to retrieve your debug SHA-1:
  ```bash
  keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
  ```
  Copy this SHA-1 value and insert it into your API Key restrictions panel under Android apps in Google Cloud Console.
* **Billing**: Google Maps SDK requires a billing account associated with the Google Cloud Console project. Ensure billing is enabled, or use a trial/demo project.

### 2. Not Receiving Email Verification Links
If users are registering but not receiving the email verification:
* **Firebase Console Email Auth**: Verify that **Email/Password** provider is enabled under **Firebase Auth -> Sign-in method**.
* **Template Customization**: Check the **Templates -> Email address verification** settings in the Firebase Auth console. Ensure the template is active and the sender name/address is configured correctly.
* **Spam/Junk Folders**: Verification emails sent from standard Firebase custom domains (e.g. `househubfyp.firebaseapp.com`) might be categorized as Spam or Junk. Always search the Spam folder.
* **Resend from App**: If an email is missed, users can open their **My Profile** tab inside the app to see their current email verification status, request a new link via the **Resend Email** button, and refresh their status using the **Refresh Status** button once verified.

