# Smart Parking Backend - Vercel Deployment

This folder contains the complete backend API for the Smart Parking System, configured for deployment on Vercel.

## Structure

```
backend/
├── api/
│   └── index.ts              # Main serverless function (all routes)
├── server/                   # Original server files (reference)
│   ├── app.ts
│   ├── routes.ts
│   ├── supabase-storage.ts
│   └── index-prod.ts
├── scripts/                  # Helper scripts
├── vercel.json              # Vercel configuration
├── package.json             # Dependencies (in root)
└── .env                     # Environment variables (in root)
```

## Quick Deploy to Vercel

### Step 1: Push Backend to GitHub

```powershell
cd backend
git init
git add .
git commit -m "Smart Parking Backend - Vercel Ready"
git remote add origin https://github.com/yourusername/smart-parking-backend.git
git push -u origin main
```

### Step 2: Import to Vercel

1. Go to https://vercel.com/dashboard
2. Click "Add New" → "Project"
3. Select "Import Git Repository"
4. Paste your GitHub repo URL
5. Select "Other" as framework
6. Set root directory to `backend/`
7. Add environment variables:
   - `SUPABASE_URL` = `https://livjynuyaafvijfeaaxe.supabase.co`
   - `SUPABASE_SERVICE_KEY` = (your service key from Supabase)
   - `SESSION_SECRET` = (random string)
8. Click "Deploy"

### Step 3: Get Your Backend URL

After successful deployment, Vercel will provide:
```
https://your-project.vercel.app
```

## Environment Variables Required

```
SUPABASE_URL=https://livjynuyaafvijfeaaxe.supabase.co
SUPABASE_SERVICE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SESSION_SECRET=your-random-secret-key-123
```

## API Endpoints

All endpoints available at your Vercel URL:

```
POST   /api/auth/signup       - Register new user
POST   /api/auth/login        - Login user
POST   /api/auth/logout       - Logout user
GET    /api/auth/me           - Get current user
POST   /api/cars              - Register vehicle (admin only)
POST   /api/scan              - Check-in/Check-out with QR
GET    /api/visits            - Get all visits (admin only)
GET    /api/visits/export     - Export visits as Excel (admin only)
```

## Testing Locally

```powershell
# Go to root directory
cd ..

# Install dependencies
npm install

# Run development server
npm run dev

# Test API
curl http://localhost:5000/api/auth/me
```

## Production Build

```powershell
# In root directory
npm run build
npm start
```

## Key Features

✅ Supabase PostgreSQL integration  
✅ User authentication with bcrypt  
✅ QR code generation and scanning  
✅ Session management  
✅ Excel export functionality  
✅ Role-based access control (admin/customer)  
✅ Automatic field mapping (snake_case ↔ camelCase)  

## Security Notes

- ⚠️ Use `SUPABASE_SERVICE_KEY` on server only (full DB access)
- ✅ Never expose service key to frontend
- ✅ Session secrets stored in Vercel environment variables
- ✅ All passwords hashed with bcrypt

## Troubleshooting

### 502 Bad Gateway
- Check environment variables in Vercel dashboard
- Verify Supabase credentials are correct
- Check Vercel logs for errors

### CORS Errors
- Already handled in api/index.ts
- Check your frontend API_URL is correct

### Session Issues
- Sessions don't persist across serverless invocations (normal)
- Consider using JWT tokens for better serverless compatibility

## Next Steps

1. ✅ Push this backend folder to GitHub
2. ✅ Deploy to Vercel
3. ✅ Get your backend URL
4. ✅ Update frontend to point to this URL
5. ✅ Test API endpoints

## Deployment Status

- Backend: ✅ Ready for Vercel
- Frontend: Update `client/src/lib/api.ts` with Vercel URL
- Database: ✅ Supabase configured

## Resources

- Vercel Docs: https://vercel.com/docs
- Supabase Docs: https://supabase.com/docs
- Express Docs: https://expressjs.com

---

**Deploy now**: Go to https://vercel.com/dashboard and import this GitHub repo! 🚀
