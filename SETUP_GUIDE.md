# Backend Folder - Complete Setup Guide

## What's in This Folder?

Everything needed to deploy your Smart Parking backend to Vercel:

```
backend/
├── api/
│   └── index.ts              ← Main serverless API handler
├── vercel.json              ← Vercel configuration
├── README.md                ← This folder's info
├── .gitignore               ← Git ignore rules
└── (other server files reference)
```

## One-Time Setup

### 1. Verify Dependencies in Root

Make sure your root `package.json` has all dependencies installed:

```powershell
cd ..  # Go to root
npm install
```

### 2. Test Backend Locally

```powershell
# In root directory
npm run dev
```

Access at: `http://localhost:5000/api/auth/me`

### 3. Create GitHub Repository for Backend

```powershell
# In backend folder
cd backend

# Initialize Git
git init
git add .
git commit -m "Initial commit - Smart Parking Backend"

# Create repo on GitHub (https://github.com/new)
# Then push:
git remote add origin https://github.com/yourusername/smart-parking-backend.git
git branch -M main
git push -u origin main
```

## Deploy to Vercel (5 Minutes)

### 1. Go to Vercel Dashboard
https://vercel.com/dashboard

### 2. Click "Add New" → "Project"

### 3. Import Your Backend GitHub Repository

- Select "Import Git Repository"
- Paste your GitHub backend repo URL
- Click "Continue"

### 4. Configure Project

- **Project Name**: `smart-parking-backend`
- **Framework**: Select "Other"
- **Root Directory**: `.` (current, or leave empty)
- Click "Continue"

### 5. Add Environment Variables

Click "Add Environment Variable" for each:

| Name | Value |
|------|-------|
| `SUPABASE_URL` | `https://livjynuyaafvijfeaaxe.supabase.co` |
| `SUPABASE_SERVICE_KEY` | (copy from your `.env`) |
| `SESSION_SECRET` | (generate random string) |

### 6. Deploy

- Click "Deploy"
- Wait 2-5 minutes
- Get your URL: `https://your-project.vercel.app`

## Testing Your Backend

### Test 1: API is Live

```powershell
Invoke-WebRequest https://your-project.vercel.app/api/auth/me
```

Expected: `{"message":"Authentication required"}`

### Test 2: Create User

```powershell
$body = @{
    username = "testuser"
    password = "Test123"
    role = "customer"
} | ConvertTo-Json

Invoke-WebRequest -Uri "https://your-project.vercel.app/api/auth/signup" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

### Test 3: Login

```powershell
$body = @{
    username = "testuser"
    password = "Test123"
} | ConvertTo-Json

Invoke-WebRequest -Uri "https://your-project.vercel.app/api/auth/login" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

## Update Your Frontend

After backend is deployed:

### Edit `client/src/lib/api.ts`

Find this line:
```typescript
const API_URL = import.meta.env.VITE_API_URL || "http://localhost:5000";
```

Change to:
```typescript
const API_URL = import.meta.env.VITE_API_URL || "https://your-project.vercel.app";
```

### Rebuild Frontend

```powershell
npm run build
npm start
```

Test login in browser!

## Continuous Deployment

Any time you push changes to GitHub:

```powershell
# In backend folder
git add .
git commit -m "Your changes"
git push
```

Vercel automatically redeploys! ✨

## API Reference

### Authentication

**Signup**
```
POST /api/auth/signup
Body: {username, password, role}
Response: {id, username, role, createdAt}
```

**Login**
```
POST /api/auth/login
Body: {username, password}
Response: {id, username, role, createdAt}
```

**Logout**
```
POST /api/auth/logout
Response: {message}
```

**Current User**
```
GET /api/auth/me
Headers: (session cookie)
Response: {id, username, role, createdAt}
```

### Vehicles (Admin)

**Register Vehicle**
```
POST /api/cars
Headers: (admin session)
Body: {plateNumber, ownerName}
Response: {car, qrCode}
```

### Parking (Public)

**Check-In/Out**
```
POST /api/scan
Body: {qrCode}
Response: {message, type, visit}
```

### Reports (Admin)

**Get All Visits**
```
GET /api/visits
Headers: (admin session)
Response: [{id, carId, plateNumber, checkInTime, checkOutTime, duration, fee, isCheckedIn}]
```

**Export to Excel**
```
GET /api/visits/export
Headers: (admin session)
Response: Excel file download
```

## Environment Variables Explained

- `SUPABASE_URL`: Your Supabase instance URL
- `SUPABASE_SERVICE_KEY`: Full-access JWT key (server-only!)
- `SESSION_SECRET`: Random string for session encryption

⚠️ Never expose `SUPABASE_SERVICE_KEY` to frontend!

## Common Issues

### Issue: Deployment Failed
**Check**: Vercel Logs (Dashboard → Project → Deployments → Click deployment → Logs)

### Issue: SUPABASE_URL not found
**Fix**: Add environment variables in Vercel Dashboard, then redeploy

### Issue: Cannot connect from frontend
**Check**: Update `API_URL` in `client/src/lib/api.ts` to your Vercel URL

### Issue: Session not persisting
**Normal**: Serverless functions don't keep state between invocations

## File Structure Explained

- `api/index.ts`: All routes + Supabase storage + Express app
- `vercel.json`: Routes all `/api/*` to your handler
- No separate files needed (everything in one function for simplicity)

## Next Steps

1. ✅ Test backend locally (`npm run dev`)
2. ✅ Push to GitHub
3. ✅ Deploy to Vercel
4. ✅ Update frontend API_URL
5. ✅ Test frontend → backend connection

## Resources

- Vercel: https://vercel.com/docs
- Supabase: https://supabase.com/docs
- Express: https://expressjs.com
- Node: https://nodejs.org/docs

---

**Your backend is ready to deploy!** 🚀

See `README.md` for quick reference.
