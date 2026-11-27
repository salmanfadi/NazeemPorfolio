# Nazeem CK – Product Designer Portfolio

A self-contained, responsive Single Page Application (SPA) portfolio website showcasing product design work, SaaS case studies, mobile and web applications.

---

## 🚀 Recommended Deployment: Netlify

**Netlify** is the most suitable platform for this project because:
1. **Zero Configuration for Static SPAs**: Native support for single-page HTML files with edge CDN routing.
2. **Instant Deployment with Netlify Drop**: You can deploy in 10 seconds by dragging and dropping this folder into [Netlify Drop](https://app.netlify.com/drop).
3. **No Build Step Required**: Unlike framework-focused hosts, Netlify serves static HTML/JS without requiring serverless edge functions or framework adapters.
4. **Pre-configured SPA Rewrites**: Includes `_redirects` and `netlify.toml` for 100% reliable client-side URL routing.

---

## 📦 Deployment Options

### Method 1: Netlify Drop (Fastest — 10 seconds, No CLI / No Git required)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and sign in.
2. Drag and drop this entire project folder (`NazeemCK-Portfolio`) into the browser window.
3. Your portfolio is live immediately with a free HTTPS URL (e.g., `https://your-name.netlify.app`)!
4. *(Optional)* Connect your custom domain in Site Settings > Domain Management.

---

### Method 2: Netlify via GitHub (Continuous Deployment)
1. Initialize Git and commit:
   ```bash
   git init
   git add .
   git commit -m "Initial commit of portfolio"
   ```
2. Push to your GitHub repository.
3. In [Netlify Dashboard](https://app.netlify.com), click **"Add new site"** > **"Import an existing project"** > **GitHub**.
4. Select your repository.
5. Set:
   - **Build command**: *(leave blank)*
   - **Publish directory**: `.` (or leave default root)
6. Click **Deploy Site**. Every future git push will automatically update your live site!

---

### Method 3: Netlify CLI (From Terminal)
Run the following in this folder:
```bash
npm run deploy:netlify
```
or
```bash
npx netlify deploy --prod
```
Follow the login prompt in your browser, choose **"Create & configure a new site"**, and it deploys immediately to production.

---

### ⚡ Alternative: Vercel
If you ever prefer to host on **Vercel**, this project includes pre-configured `vercel.json` rewrites and headers.

#### Deploy via Vercel CLI:
```bash
npm run deploy:vercel
```
or
```bash
npx vercel --prod
```

#### Deploy via Vercel Dashboard:
1. Push this folder to GitHub.
2. In [Vercel](https://vercel.com/new), import the repository.
3. Framework Preset: **Other**.
4. Root Directory: `./` (default).
5. Build Command: *(leave empty)*.
6. Click **Deploy**.

---

## 💻 Local Preview
To preview locally on your machine:
```bash
npm start
```
This runs a local static web server at `http://localhost:3000`.
