# Quick Deployment Checklist ✅

## Pre-Deployment (Local)

- [ ] `npm install` - Install frontend dependencies
- [ ] `cd server && npm install` - Install backend dependencies
- [ ] `npm run build` - Build production frontend
- [ ] Verify `.env.production` has correct API URL
- [ ] Test locally: `npm run dev` + `node server/index.js`

## In Hostinger hPanel

### File Manager

- [ ] Upload `dist/` folder contents to `public_html`
- [ ] Upload `server/` folder to `public_html/backend`
- [ ] Make sure `package.json` exists in root (`public_html`)

### Node.js Configuration

- [ ] Set Node.js version to 18+
- [ ] Set Document Root to `public_html`
- [ ] Add Environment Variable: `NODE_ENV=production`
- [ ] Add Environment Variable: `PORT=5000`

### Terminal/Command Line

- [ ] Run: `npm install`
- [ ] Run: `cd backend && npm install` (or wherever you put server files)

### Application Control

- [ ] Click "Restart Application" or "Rebuild Application"
- [ ] Wait for application to start (check logs)

## Post-Deployment

### Test Frontend

- [ ] Visit `https://suwaya.oncodetechsolution.com` in browser
- [ ] Check if Hospital System loads
- [ ] Open Developer Console (F12) - Check for errors

### Test API

- [ ] Go to Network tab in DevTools
- [ ] Try accessing Doctors page
- [ ] Verify API calls go to `https://suwaya.oncodetechsolution.com/api/*`
- [ ] Check for 200 responses (not 404 or CORS errors)

### Check Logs

- [ ] View Hostinger logs for any errors
- [ ] No JavaScript console errors in browser

## If Something Breaks

1. **Check Error Logs** - Hostinger hPanel → Logs
2. **Test API Manually**
   ```bash
   curl https://suwaya.oncodetechsolution.com/api/doctors
   ```
3. **Rollback**
   - Re-upload dist/ files
   - Restart application

## Future Updates

Every time you update the code:

```bash
npm run build                              # Build frontend
# Upload new dist/ folder contents to Hostinger
# Restart Node.js app in hPanel
```

---

**Domain:** https://suwaya.oncodetechsolution.com
**API Base:** https://suwaya.oncodetechsolution.com/api
**Backup Plan:** Keep a backup of working version before deploying
