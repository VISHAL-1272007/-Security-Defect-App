# Render Deployment Guide

## Prerequisites
- GitHub account
- Render account (free tier available at https://render.com)
- Code pushed to a GitHub repository

## Step 1: Push Code to GitHub

If you haven't already, create a GitHub repository and push your code:

```bash
# Initialize git if not already done
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Ready for Render deployment"

# Add remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

## Step 2: Deploy on Render

### Option A: Using Blueprint (Recommended - Automatic)

1. Go to https://render.com/
2. Sign in with your GitHub account
3. Click **"New"** → **"Blueprint"**
4. Connect your GitHub repository
5. Render will automatically detect `render.yaml` and configure everything
6. Click **"Apply"** to start deployment

### Option B: Manual Setup

1. Go to https://render.com/
2. Click **"New"** → **"Web Service"**
3. Connect your GitHub repository
4. Configure the service:
   - **Name**: secure-defect-app
   - **Region**: Oregon (US West)
   - **Branch**: main
   - **Runtime**: Node
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm run serve`
5. Click **"Advanced"** to add environment variables

## Step 3: Configure Environment Variables

Add these 7 environment variables in Render dashboard:

| Key | Value (from your .env file) |
|-----|----------------------------|
| `VITE_FIREBASE_API_KEY` | Your Firebase API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Your Firebase auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Your Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Your Firebase storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Your Firebase messaging sender ID |
| `VITE_FIREBASE_APP_ID` | Your Firebase app ID |
| `VITE_USE_MOCK_AUTH` | `false` |

**Important**: Copy these exact values from your `.env` file.

## Step 4: Update Firebase Console

After deployment, you'll get a Render URL like: `https://secure-defect-app.onrender.com`

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **security-defeater-app**
3. Go to **Authentication** → **Settings** → **Authorized domains**
4. Click **"Add domain"**
5. Add your Render domain: `secure-defect-app.onrender.com` (without https://)
6. Save changes

## Step 5: Monitor Deployment

- First deployment takes 3-5 minutes
- Watch the build logs in Render dashboard
- Expected output:
  ```
  Installing dependencies... (~461 packages)
  Building with Vite...
  ✓ built in ~30s
  Starting server on port $PORT...
  ```

## Step 6: Test Your Deployment

Once deployed, visit your Render URL and test:

1. ✅ **Google Login** - Sign in with Google account
2. ✅ **Phone Login** - Sign in with phone number
3. ✅ **Camera Capture** - Take a photo, run AI detection
4. ✅ **Video Analysis** - Upload video, select FPS, view results
5. ✅ **Cloud Backup** - Check if results save to Firebase Storage

## Troubleshooting

### Build Fails
- Check that all dependencies are in `package.json`
- Verify Node version compatibility (requires Node 18+)
- Review build logs for specific errors

### Authentication Not Working
- Ensure all 6 Firebase env vars are set correctly in Render
- Verify Render domain is added to Firebase authorized domains
- Check browser console for CORS or auth errors

### App Not Loading
- Verify `serve` script exists in package.json
- Check that build command completed successfully
- Ensure start command uses `$PORT` variable (not hardcoded)

### Free Tier Limitations
- ⏰ Auto-sleeps after 15 minutes of inactivity
- 🐌 First request after sleep takes 30-60 seconds (cold start)
- 💾 512 MB RAM limit
- ⏱️ 750 hours/month free (sufficient for demos/testing)

## Post-Deployment Checklist

- [ ] Code pushed to GitHub
- [ ] Render service created and deployed
- [ ] All 7 environment variables configured
- [ ] Firebase authorized domains updated
- [ ] Google login tested
- [ ] Phone login tested
- [ ] AI detection tested
- [ ] Video analysis tested
- [ ] Cloud backup verified

## Continuous Deployment

Render automatically redeploys when you push to your main branch:

```bash
git add .
git commit -m "Update feature"
git push origin main
# Render will automatically rebuild and deploy
```

## Your Deployment URLs

- **Render**: https://secure-defect-app.onrender.com (after deployment)
- **Firebase Console**: https://console.firebase.google.com/project/security-defeater-app
- **GitHub Repo**: (add your repo URL here)

---

**Need Help?** Check Render documentation: https://render.com/docs
