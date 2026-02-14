# Secure Defect App - Testing Guide

## What's Been Set Up

### Completed Changes:
1. **Environment Configuration** (.env and .env.example)
   - Firebase API keys configuration
   - Mock authentication mode toggle

2. **Authentication System** (src/context/AuthContext.jsx)
   - Mock Google Login
   - Mock Phone OTP verification
   - Session persistence in localStorage

3. **Firebase Configuration** (src/firebase.js)
   - Graceful handling of missing credentials
   - Automatic mock mode fallback

---

## How to Test

### Option 1: Quick Test (Mock Mode - No Firebase Setup Needed)

1. Start the development server:
   ```
   npm run dev
   ```

2. Open the app in your browser (usually http://localhost:5173)

3. Test Login Flow:
   - Click "Login with Google" -> Instant mock login
   - Or "Login with Mobile" -> Enter any phone number
   - For OTP: Enter any 6-digit code (e.g., 123456)

4. Test Features:
   - Click "Start New Inspection"
   - Allow camera access
   - Click capture button
   - View results with pass/fail detection

---

### Option 2: Real Firebase Authentication

#### Step 1: Create Firebase Project

1. Go to: https://console.firebase.google.com/
2. Click: "Add project" -> Name: secure-defect-app
3. Disable: Google Analytics (not needed)
4. Wait for project creation -> Click "Continue"

#### Step 2: Add Web App

1. Click: (Web icon) -> Register app -> "secure-defect-app"
2. Copy all the firebaseConfig values
3. Click: "Register app"

#### Step 3: Enable Authentication

**Google Sign-in:**
1. Go to Authentication -> Sign-in method
2. Click Google -> Enable "Enable" toggle
3. Select email support -> Save

**Phone Authentication:**
1. Go to Authentication -> Sign-in method
2. Click Phone -> Enable "Enable" toggle
3. Note: You may need to verify your phone number with Firebase
4. reCAPTCHA is automatically configured

#### Step 4: Update Environment Variables

Edit .env file:
```
VITE_FIREBASE_API_KEY=your_api_key_from_firebase_console
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id

# Disable mock mode
VITE_USE_MOCK_AUTH=false
```

#### Step 5: Restart and Test

```
npm run dev
```

---

## Test Scenarios

### Mock Mode Tests:

| Feature | Expected Result |
|---------|----------------|
| Google Login | Logged in as "Test User" |
| Phone + Any OTP | Logged in with phone number |
| Camera Capture | Shows camera preview |
| Results Display | Shows PASS/FAIL with confidence |
| History | Saves and displays past inspections |
| Logout | Returns to login screen |
| Refresh Page | Stays logged in (localStorage) |

### Real Firebase Tests:

| Feature | Expected Result |
|---------|----------------|
| Google Login | Redirects to Google, then logs in |
| Phone + Real OTP | Receives SMS, verifies successfully |
| Error Handling | Shows Firebase error messages |

---

## Troubleshooting

### Camera access denied
- Allow camera permissions in browser
- Use HTTPS or localhost for camera access
- On mobile: Use device camera, not web cam

### Firebase not configured
- Check .env file exists
- Ensure all Firebase values are filled
- Restart dev server after changes

### reCAPTCHA error
- Check Firebase Authentication -> Sign-in method
- Verify reCAPTCHA is enabled
- Add localhost to authorized domains (Firebase Console -> Authentication -> Settings)

### White screen on load
- Check browser console (F12)
- Look for Firebase initialization errors
- Try mock mode first: VITE_USE_MOCK_AUTH=true

---

## Quick Reference

| Command | Description |
|---------|-------------|
| npm run dev | Start development server |
| npm run build | Build for production |
| npm run preview | Preview production build |
| npm run lint | Run ESLint |

---

## API Keys Location

**Firebase Console:** https://console.firebase.google.com/
1. Project Overview -> Project Settings
2. General tab -> "Your apps" section
3. Click on web app to see config

**Environment Variables:**
- .env - Your actual keys (not committed to git)
- .env.example - Template for reference (safe to commit)

---

## Success Checklist

- App starts without errors
- Mock login works (Google + Phone)
- Camera capture works
- Results display correctly
- History saves properly
- OR Real Firebase login works

---

## Need Help?

If you encounter issues:
1. Check browser console for errors
2. Verify Firebase console configuration
3. Ensure all .env variables are set correctly
4. Restart dev server after configuration changes

