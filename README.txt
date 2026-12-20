Hospital BI Dashboard — Vercel-ready static deployment

CONTENTS
- index.html: standalone dashboard with embedded CSS and JavaScript
- vercel.json: minimal Vercel configuration for static hosting

DEPLOY WITH VERCEL
1. Extract this ZIP file on your computer.
2. Open https://vercel.com/new and sign in.
3. Create a new project and import/upload the extracted project folder using the available Vercel deployment workflow, or deploy with the Vercel CLI:

   npm install -g vercel
   cd vercel-hospital-dashboard
   vercel

4. Follow the prompts. No build command or environment variables are required for this static demo.
5. For a production URL, run `vercel --prod` after the initial deployment, if using the CLI.
6. Copy the URL Vercel provides and share it.

IMPORTANT
This is a demo dashboard using synthetic/demo data and browser-side behavior. Hosting it publicly does not add authentication, server-side access controls, a persistent database, or real hospital-system integrations. Do not enter or upload real patient or confidential hospital data.
