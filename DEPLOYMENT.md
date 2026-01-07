# Deployment Checklist

## Pre-Deployment Setup

### 1. Supabase Setup
- [ ] Create Supabase project
- [ ] Set up database tables (users, strategies, discussions)
- [ ] Get SUPABASE_URL and SUPABASE_ANON_KEY
- [ ] Configure Row Level Security (RLS) policies

### 2. Environment Variables
- [ ] Update `backend/.env` with real Supabase credentials
- [ ] Generate secure JWT_SECRET (use: `openssl rand -base64 32`)
- [ ] Verify all environment variables are set

### 3. Code Quality
- [ ] Run `npm run build` in frontend directory
- [ ] Check for TypeScript errors
- [ ] Test API endpoints locally
- [ ] Verify all hardcoded URLs are replaced with environment variables

## Vercel Deployment

### 1. Deploy Application
```bash
# From project root
vercel
```

### 2. Configure Environment Variables in Vercel Dashboard
Go to your project settings and add:

**Production Environment Variables:**
- `SUPABASE_URL` = `https://your-project.supabase.co`
- `SUPABASE_ANON_KEY` = `your_supabase_anon_key`
- `JWT_SECRET` = `your_secure_jwt_secret`
- `NODE_ENV` = `production`

### 3. Verify Deployment
- [ ] Frontend loads correctly
- [ ] API endpoints respond (check /health endpoint)
- [ ] User registration/login works
- [ ] Strategies page loads data
- [ ] No console errors

## Post-Deployment

### 1. Test Core Features
- [ ] User signup/login
- [ ] Strategy browsing
- [ ] Strategy detail pages
- [ ] Subscription flow
- [ ] MetaMask connection (if applicable)

### 2. Performance Check
- [ ] Page load times < 3 seconds
- [ ] API response times < 1 second
- [ ] Mobile responsiveness
- [ ] Cross-browser compatibility

### 3. Security Verification
- [ ] HTTPS enabled
- [ ] Environment variables not exposed in frontend
- [ ] JWT tokens working correctly
- [ ] CORS configured properly

## Troubleshooting

### Common Issues:

**Build Failures:**
- Check Node.js version compatibility
- Verify all dependencies are installed
- Check for TypeScript errors

**API Connection Issues:**
- Verify Supabase credentials
- Check CORS settings
- Ensure environment variables are set in Vercel

**Frontend Issues:**
- Check browser console for errors
- Verify API_URL environment variable
- Test API endpoints directly

### Useful Commands:
```bash
# Check build locally
cd frontend && npm run build

# Test backend locally
cd backend && npm start

# Check Vercel logs
vercel logs

# Redeploy
vercel --prod
```

## Success Criteria
- [ ] Application accessible at Vercel URL
- [ ] All core features working
- [ ] No critical errors in logs
- [ ] Performance meets requirements
- [ ] Security best practices implemented