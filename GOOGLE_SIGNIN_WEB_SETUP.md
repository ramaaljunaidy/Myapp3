# Google Sign-In Web Setup Guide

## 🔧 Fix: "ClientID not set" Error

This error occurs because Google Sign-In for web requires a Client ID to be configured.

## Step 1: Get Your Google OAuth Client ID

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **chatbot-28765**
3. Go to **Authentication** → **Sign-in method**
4. Click on **Google** provider
5. Under **Web SDK configuration**, you'll see:
   - **Web client ID**: `xxxxxx-xxxxx.apps.googleusercontent.com`
   - Copy this Client ID

## Step 2: Add Client ID to web/index.html

1. Open `web/index.html`
2. Find the line:
   ```html
   <meta name="google-signin-client_id" content="YOUR_CLIENT_ID_HERE">
   ```
3. Replace `YOUR_CLIENT_ID_HERE` with your actual Client ID from Step 1
4. Example:
   ```html
   <meta name="google-signin-client_id" content="452570329171-xxxxxxxxxxxxx.apps.googleusercontent.com">
   ```

## Step 3: Alternative - Set Client ID Programmatically

If you prefer to set it in code instead of the meta tag:

1. Open `lib/main.dart`
2. Find the `_handleGoogleSignIn` method
3. Uncomment and update this line:
   ```dart
   final GoogleSignIn googleSignIn = GoogleSignIn(
     scopes: ['email', 'profile'],
     clientId: kIsWeb ? 'YOUR_WEB_CLIENT_ID_HERE.apps.googleusercontent.com' : null,
   );
   ```
4. Replace `YOUR_WEB_CLIENT_ID_HERE` with your actual Client ID

## Step 4: Verify Configuration

1. Make sure Google Sign-In is **Enabled** in Firebase Console
2. Make sure you've added the **Support email** in Firebase Console
3. Restart your web app
4. Try Google Sign-In again

## 📝 Important Notes

- **The meta tag method is recommended** - it's simpler and cleaner
- The Client ID format is: `xxxxxx-xxxxx.apps.googleusercontent.com`
- Make sure there are no extra spaces or quotes in the meta tag
- After updating `web/index.html`, you may need to do a **hard refresh** (Ctrl+Shift+R) or restart the dev server

## ✅ Verification Checklist

- [ ] Google Sign-In enabled in Firebase Console
- [ ] Support email added in Firebase Console
- [ ] Web Client ID copied from Firebase Console
- [ ] Client ID added to `web/index.html` meta tag
- [ ] Web app restarted
- [ ] Google Sign-In tested successfully

## 🐛 Troubleshooting

### Still getting "ClientID not set" error?
- Check that the meta tag is in the `<head>` section
- Verify the Client ID is correct (no typos)
- Make sure there are no quotes around the Client ID in the meta tag
- Try clearing browser cache and hard refresh

### "Invalid client" error?
- Verify the Client ID matches exactly what's in Firebase Console
- Make sure you're using the **Web** Client ID, not Android/iOS

### Sign-in works but redirects to wrong page?
- Check your authorized redirect URIs in Firebase Console
- Make sure your domain is added to authorized domains

