# Production Deployment Guide

## Vercel Deployment Setup

### 1. Environment Variables
Set these in your Vercel dashboard (Settings → Environment Variables):

**Backend Environment Variables:**
- `SUPABASE_URL`: Your Supabase project URL
- `SUPABASE_ANON_KEY`: Your Supabase anon/public key  
- `JWT_SECRET`: A secure random string for JWT signing
- `NODE_ENV`: production

### 2. Domain Configuration
After deployment, update these files with your actual domain:

**frontend/.env.production:**
```
VITE_API_URL=https://YOUR_DOMAIN.vercel.app/api
```

**backend/src/index.js:**
Update CORS origin to include your domain:
```javascript
origin:['https://YOUR_DOMAIN.vercel.app']
```

### 3. Deployment Steps

1. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Production ready"
   git push origin main
   ```

2. **Deploy to Vercel:**
   - Connect your GitHub repo to Vercel
   - Set environment variables in Vercel dashboard
   - Deploy automatically

3. **Update Domain References:**
   - Replace `YOUR_DOMAIN` with your actual Vercel domain
   - Redeploy after domain updates

### 4. Project Structure
```
├── frontend/          # React frontend (Vite)
├── backend/           # Node.js API server
├── vercel.json        # Vercel deployment config
└── README.md          # This file
```

### 5. API Endpoints
- Frontend: `https://YOUR_DOMAIN.vercel.app`
- Backend API: `https://YOUR_DOMAIN.vercel.app/api`
- Health Check: `https://YOUR_DOMAIN.vercel.app/api/health`

### 6. Local Development
```bash
# Frontend
cd frontend && npm run dev

# Backend  
cd backend && npm run dev
```
