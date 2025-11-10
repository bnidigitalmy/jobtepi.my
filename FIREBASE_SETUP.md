# Firebase Setup Guide

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project"
3. Name: **JobTepi**
4. Enable Google Analytics (optional)
5. Click "Create project"

## Step 2: Add Android App

1. Click Android icon
2. Package name: `com.jobtepi.app`
3. Download `google-services.json`
4. Place in `android/app/` folder

## Step 3: Add iOS App

1. Click iOS icon
2. Bundle ID: `com.jobtepi.app`
3. Download `GoogleService-Info.plist`
4. Place in `ios/Runner/` folder

## Step 4: Enable Authentication

1. Go to Authentication
2. Click "Get started"
3. Enable "Email/Password"

## Step 5: Setup Firestore

1. Go to Firestore Database
2. Click "Create database"
3. Start in "Production mode"
4. Choose location: asia-southeast1

## Step 6: Setup Security Rules

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId;
    }
    
    match /tasks/{taskId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
    }
    
    match /submissions/{submissionId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
    
    match /transactions/{transactionId} {
      allow read: if request.auth.uid == resource.data.userId;
      allow create: if request.auth != null;
    }
  }
}
```

## Step 7: Install FlutterFire CLI

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Done! 🚀
