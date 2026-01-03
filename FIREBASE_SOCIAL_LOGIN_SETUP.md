# Firebase Social Login Setup Guide

## ✅ What Has Been Implemented

1. **Packages Added:**
   - `google_sign_in: ^6.2.1` - For Google Sign-In
   - `flutter_facebook_auth: ^7.1.2` - For Facebook Sign-In

2. **Code Implementation:**
   - Google Sign-In fully implemented in both Login and SignUp screens
   - Facebook Sign-In fully implemented in both Login and SignUp screens
   - Error handling and user feedback added
   - Loading indicators during authentication
   - Success messages with user's display name

## 🔧 Firebase Console Configuration Required

### Step 1: Enable Google Sign-In

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **chatbot-28765**
3. Navigate to **Authentication** > **Sign-in method**
4. Click on **Google** provider
5. Toggle **Enable** to ON
6. Enter your **Support email** (required)
7. Click **Save**

### Step 2: Enable Facebook Sign-In

1. In Firebase Console, go to **Authentication** > **Sign-in method**
2. Click on **Facebook** provider
3. Toggle **Enable** to ON
4. You'll need:
   - **App ID** from [Facebook Developers](https://developers.facebook.com/)
   - **App Secret** from Facebook Developers
5. Enter the **OAuth redirect URI** provided by Firebase
6. Click **Save**

### Step 3: Facebook App Setup (if not already done)

1. Go to [Facebook Developers](https://developers.facebook.com/)
2. Create a new app or select existing app
3. Add **Facebook Login** product
4. Configure **OAuth Redirect URIs**:
   - Add the redirect URI from Firebase Console
   - Format: `https://chatbot-28765.firebaseapp.com/__/auth/handler`
5. Copy **App ID** and **App Secret** to Firebase Console

### Step 4: Android Configuration (if needed)

For Google Sign-In on Android:
1. In Firebase Console, go to **Project Settings** > **Your apps**
2. Select your Android app
3. Download `google-services.json` (already in project)
4. Add SHA-1 fingerprint:
   - Run: `keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android`
   - Copy SHA-1 and add to Firebase Console

### Step 5: iOS Configuration (if needed)

For Google Sign-In on iOS:
1. In Firebase Console, go to **Project Settings** > **Your apps**
2. Select your iOS app
3. Download `GoogleService-Info.plist` (if not already in project)
4. Add URL scheme to `Info.plist`:
   ```xml
   <key>CFBundleURLTypes</key>
   <array>
     <dict>
       <key>CFBundleURLSchemes</key>
       <array>
         <string>com.googleusercontent.apps.YOUR_CLIENT_ID</string>
       </array>
     </dict>
   </array>
   ```

## 🧪 Testing

1. **Google Sign-In:**
   - Click the Google button
   - Select a Google account
   - Should navigate to HomeScreen on success

2. **Facebook Sign-In:**
   - Click the Facebook button
   - Login with Facebook credentials
   - Should navigate to HomeScreen on success

## ⚠️ Important Notes

- **Web Platform:** Both providers work out of the box on web
- **Android:** Requires SHA-1 fingerprint configuration
- **iOS:** Requires URL scheme configuration in Info.plist
- **Facebook:** Requires Facebook App setup and OAuth redirect URI configuration

## 🐛 Troubleshooting

### Google Sign-In Issues:
- Check if Google provider is enabled in Firebase Console
- Verify SHA-1 fingerprint is added (Android)
- Check if `google-services.json` is in the correct location

### Facebook Sign-In Issues:
- Verify Facebook App ID and Secret are correct
- Check OAuth redirect URI matches in both Firebase and Facebook
- Ensure Facebook Login product is added to Facebook App

## 📝 Next Steps

1. Enable providers in Firebase Console (Steps 1-2)
2. Configure Facebook App (Step 3)
3. Test authentication flow
4. Handle user data storage in Firestore (optional)

