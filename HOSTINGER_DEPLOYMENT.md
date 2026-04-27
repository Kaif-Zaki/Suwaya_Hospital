# Hostinger Deployment Guide for Hospital System

## Overview

Your Hospital System is now configured to deploy on Hostinger at `suwaya.oncodetechsolution.com` with both frontend and API.

## Prerequisites

- Hostinger account with hPanel access
- Node.js installed locally
- Git (optional but recommended)

---

## Part 1: Local Preparation

### 1. Build the Frontend

```bash
npm install
npm run build
```

This creates a `dist/` folder with production-ready files.

### 2. Prepare the Backend

```bash
cd server
npm install
```

---

## Part 2: Deploy to Hostinger

### Option A: Using Node.js Application (Recommended)

1. **In hPanel - Go to Websites → Your Site → Application**
   - Select Node.js version 18 or higher
   - Set Document Root to: `public_html` or `www`

2. **Upload Files via File Manager**
   - Navigate to `public_html` in hPanel File Manager
   - Create a `backend` folder for the API
   - Upload backend files: `server/index.js`, `server/db.js`, `server/package.json`
   - Upload frontend files: contents of `dist/` folder to `public_html`

3. **Set Environment Variables in hPanel**
   - Go to Node.js → Environment Variables
   - Add:
     ```
     PORT=5000
     NODE_ENV=production
     ```

4. **Create or Edit package.json**
   - Ensure your root `package.json` has:
     ```json
     {
       "scripts": {
         "start": "node server/index.js"
       }
     }
     ```

5. **Install Dependencies**
   - In hPanel Terminal or use the Node.js package manager:
     ```bash
     npm install
     cd server && npm install
     ```

6. **Restart Application**
   - Restart the Node.js application in hPanel

---

## Part 3: Configure API Endpoints

### Update API Configuration

Your API is already configured in `.env.production`:

```
VITE_API_URL=https://suwaya.oncodetechsolution.com/api
```

This is automatically used when you build for production:

```bash
npm run build
```

---

## Part 4: Verify The Deployment

1. **Test Frontend**
   - Visit: `https://suwaya.oncodetechsolution.com`
   - Should load your Hospital System

2. **Test API**
   - Open browser console (F12)
   - Check Network tab for API calls
   - Should see requests to `https://suwaya.oncodetechsolution.com/api/doctors`, etc.

3. **Check Logs**
   - Hostinger hPanel → Logs
   - Look for any error messages

---

## Part 5: SSL Certificate

✅ Hostinger automatically provides SSL certificates through AutoSSL.

- Your site is secure at `https://suwaya.oncodetechsolution.com`
- HTTPS is enabled by default

---

## Troubleshooting

### API Calls Returning 404

- Check CORS configuration in `server/index.js`
- Verify API server is running: `curl https://suwaya.oncodetechsolution.com/api/doctors`

### Mixed Content Error (HTTP + HTTPS)

- Ensure `.env.production` uses `https://suwaya.oncodetechsolution.com/api`
- Rebuild: `npm run build`

### Cannot Connect to Database

- Verify `server/db.js` path is correct
- Ensure database file has correct permissions

### Node.js Application Won't Start

- Check logs in hPanel
- Verify `package.json` exists in backend directory
- Test locally first: `node server/index.js`

---

## Build for Production

When you're ready to deploy changes:

```bash
# 1. Update code locally
# 2. Test with: npm run dev

# 3. Build production
npm run build

# 4. Upload dist/ folder contents to public_html via hPanel File Manager

# 5. Restart Node.js application in hPanel
```

---

## Important Files

- `.env.production` - Production API endpoint
- `.env.development` - Development API endpoint
- `vite.config.js` - Vite configuration with dev proxy
- `server/index.js` - Express API server
- `dist/` - Built frontend (generated after `npm run build`)

---

## Support

If you encounter issues:

1. Check hPanel Node.js logs
2. Test API locally: `npm run dev` (frontend) + `node server/index.js` (backend)
3. Verify domain DNS settings in hPanel
