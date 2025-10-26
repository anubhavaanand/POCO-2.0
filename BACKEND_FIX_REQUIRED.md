# 🔧 Backend Issues & Fixes Required

**Date:** October 26, 2025  
**Issue:** GitHub OAuth sign-up failing with `{"message":"Internal Server Error"}`  
**Backend URL:** https://poco-backend-xtqk.onrender.com

---

## 🐛 Current Problem

When users try to sign up with GitHub through the browser extension, the callback URL fails:

```
URL: https://poco-backend-xtqk.onrender.com/auth/github/callback?code=5c14e8335d09f49540b3
Response: {"message":"Internal Server Error"}
Status: 500
```

---

## ✅ Required Fixes

### **1. Check Render Environment Variables** (MOST CRITICAL)

Go to Render Dashboard → Your Service (`poco-backend-xtqk`) → **Environment** tab

**Required Environment Variables:**

```bash
GITHUB_CLIENT_ID=your_actual_github_oauth_client_id
GITHUB_CLIENT_SECRET=your_actual_github_oauth_client_secret
GITHUB_CALLBACK_URL=https://poco-backend-xtqk.onrender.com/auth/github/callback

# If using a database:
DATABASE_URL=your_mongodb_or_postgres_connection_string

# Optional but recommended:
NODE_ENV=production
PORT=10000
JWT_SECRET=your_random_secret_key_for_tokens
```

**How to get GitHub OAuth credentials:**
1. Go to: https://github.com/settings/developers
2. Select your POCO OAuth App (or create one if missing)
3. Copy the Client ID
4. Generate a new Client Secret (you can't view old ones)
5. Add them to Render environment variables

---

### **2. Verify GitHub OAuth App Settings**

**Location:** https://github.com/settings/developers

**Required Settings:**
- **Application name:** POCO (or whatever you named it)
- **Homepage URL:** `https://poco-backend-xtqk.onrender.com` (or `https://4bhis1.github.io/POCO/`)
- **Authorization callback URL:** `https://poco-backend-xtqk.onrender.com/auth/github/callback`

⚠️ **IMPORTANT:** The callback URL must match EXACTLY (including https, no trailing slash)

---

### **3. Check Backend Logs on Render**

1. Go to Render Dashboard → Your Service → **Logs** tab
2. Look for errors around the time of sign-up attempts
3. Common errors to look for:
   - `GITHUB_CLIENT_ID is not defined`
   - `GITHUB_CLIENT_SECRET is not defined`
   - `TypeError: Cannot read property`
   - `fetch failed` or `network error`
   - Database connection errors

---

### **4. Typical Backend Code Issues**

If you have access to the backend code, check the OAuth callback route:

**Expected file location:** `routes/auth.js` or `controllers/authController.js`

**Common issues:**

```javascript
// ❌ WRONG - Missing error handling
router.get('/auth/github/callback', async (req, res) => {
  const { code } = req.query;
  const response = await fetch(/* ... */); // No try-catch!
  const data = await response.json();
  // If this fails, user sees "Internal Server Error"
});

// ✅ CORRECT - With proper error handling
router.get('/auth/github/callback', async (req, res) => {
  try {
    const { code } = req.query;
    
    if (!code) {
      return res.status(400).json({ message: 'Code is required' });
    }
    
    // Exchange code for access token
    const tokenResponse = await fetch('https://github.com/login/oauth/access_token', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      body: JSON.stringify({
        client_id: process.env.GITHUB_CLIENT_ID,
        client_secret: process.env.GITHUB_CLIENT_SECRET,
        code: code,
        redirect_uri: process.env.GITHUB_CALLBACK_URL
      })
    });
    
    const tokenData = await tokenResponse.json();
    
    if (tokenData.error) {
      console.error('GitHub OAuth Error:', tokenData);
      return res.status(400).json({ message: tokenData.error_description });
    }
    
    // Get user info from GitHub
    const userResponse = await fetch('https://api.github.com/user', {
      headers: {
        'Authorization': `Bearer ${tokenData.access_token}`
      }
    });
    
    const githubUser = await userResponse.json();
    
    // Save user to database or create JWT token
    // ... your logic here
    
    res.json({ success: true, user: githubUser });
    
  } catch (error) {
    console.error('GitHub OAuth Callback Error:', error);
    res.status(500).json({ message: 'Internal Server Error', error: error.message });
  }
});
```

---

### **5. CORS Configuration**

The backend must allow requests from the browser extension and frontend:

```javascript
// In your main server file (e.g., index.js, server.js)
const cors = require('cors');

app.use(cors({
  origin: [
    'chrome-extension://YOUR_EXTENSION_ID',
    'https://4bhis1.github.io',
    'http://localhost:3000' // for local development
  ],
  credentials: true
}));
```

---

## 🧪 How to Test After Fixing

### Test 1: Check if backend is running
```bash
curl https://poco-backend-xtqk.onrender.com/
# Should return something (not "Cannot GET /")
```

### Test 2: Test the OAuth callback endpoint
```bash
curl -v https://poco-backend-xtqk.onrender.com/auth/github/callback?code=test123
# Should NOT return {"message":"Internal Server Error"}
# Expected: 400 error about invalid code (which is fine) OR a redirect
```

### Test 3: Check environment variables are loaded
Add a test endpoint in your backend:

```javascript
router.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    githubClientIdConfigured: !!process.env.GITHUB_CLIENT_ID,
    githubCallbackUrl: process.env.GITHUB_CALLBACK_URL || 'NOT SET'
  });
});
```

Then test:
```bash
curl https://poco-backend-xtqk.onrender.com/health
```

---

## 📋 Deployment Checklist

After making changes:

- [ ] Update environment variables in Render
- [ ] Verify GitHub OAuth app settings
- [ ] Push backend code changes (if any) to Git
- [ ] Render will auto-deploy (wait ~2-3 minutes)
- [ ] Check Render logs for any startup errors
- [ ] Test the OAuth flow from the browser extension
- [ ] Verify users can sign up successfully

---

## 🆘 Still Not Working?

If the issue persists after all fixes:

1. **Share the Render logs** - Go to Logs tab, copy recent errors
2. **Check the backend Git repository** - Make sure latest code is deployed
3. **Verify the GitHub OAuth app** - Sometimes needs to be recreated
4. **Test with a different OAuth code** - The code expires after ~10 minutes

---

## 📞 Contact

For help with backend deployment:
- Render Dashboard: https://dashboard.render.com/
- GitHub OAuth Apps: https://github.com/settings/developers
- Backend URL: https://poco-backend-xtqk.onrender.com

---

**Note:** The frontend (React app) in this repository is working fine. The issue is only in the backend deployed on Render.
