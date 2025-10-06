# Next.js cPanel Deployment Guide

## Your project is now ready for cPanel deployment!

### Files Modified/Created:
✅ Updated `package.json` - Removed --turbopack from build script
✅ Created `server.js` - Custom server for cPanel Node.js hosting
✅ Built project successfully - `.next` folder created
✅ Created `.cpanelignore` - Files to exclude during upload

### What to Upload to cPanel:

**INCLUDE these files/folders:**
- `src/` - Your source code
- `public/` - Static assets
- `.next/` - Built production files (IMPORTANT!)
- `package.json` - Dependencies
- `server.js` - Custom server file
- `next.config.ts` - Next.js configuration
- `tsconfig.json` - TypeScript configuration
- `postcss.config.mjs` - PostCSS configuration
- `eslint.config.mjs` - ESLint configuration

**EXCLUDE these files/folders:**
- `node_modules/` (will be installed on server)
- `.git/` 
- `.next/cache/`
- `.env` files
- `README.md`

### cPanel Setup Steps:

1. **Compress your project:**
   - ZIP all the INCLUDE files above
   - Do NOT include node_modules (it will be installed automatically)

2. **Upload to cPanel:**
   - Use File Manager to upload and extract your ZIP file
   - Place in your domain's document root or subdirectory

3. **Create Node.js App in cPanel:**
   - Go to "Node.js Apps" in cPanel
   - Click "Create Application"
   - Settings:
     - Node.js Version: 18.x or higher
     - Application Mode: Production
     - Application Root: Path to your uploaded files
     - Application Startup File: `server.js`
     - Application URL: Your domain/subdirectory

4. **Install Dependencies:**
   - In the Node.js App interface, go to "Package.json" tab
   - Click "Run NPM Install"

5. **Set Environment Variables:**
   - NODE_ENV: production
   - PORT: (usually auto-configured by cPanel)

6. **Start the Application:**
   - Click "Start App" in cPanel
   - Your Next.js app should now be live!

### Troubleshooting:
- Check Node.js version compatibility (requires 18+)
- Verify file permissions (755 for directories, 644 for files)
- Monitor application logs in cPanel for errors
- Ensure all dependencies install correctly

Your project is ready to deploy! 🚀