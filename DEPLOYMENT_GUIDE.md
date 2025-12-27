# 🚀 Deployment Guide - GitHub & Vercel

## 📁 Files to Upload to GitHub

Upload **ALL** files and folders **EXCEPT**:
- ❌ `node_modules/` (will be installed via npm)
- ❌ `.next/` (build output, auto-generated)
- ❌ `.env.local` (contains secrets - NEVER commit!)
- ❌ `package-lock.json` (optional, but usually committed)

### ✅ Complete File Structure to Upload:

```
ammad-portfolio/
├── src/                          # ✅ Source code
│   ├── app/                      # ✅ Next.js App Router pages
│   ├── components/               # ✅ React components
│   └── lib/                      # ✅ Utilities & Supabase
├── public/                       # ✅ Static assets (if any)
├── .gitignore                    # ✅ Git ignore file
├── .eslintrc.json                # ✅ ESLint config
├── next.config.ts                # ✅ Next.js config
├── package.json                  # ✅ Dependencies
├── postcss.config.mjs            # ✅ PostCSS config
├── tailwind.config.ts            # ✅ Tailwind config
├── tsconfig.json                 # ✅ TypeScript config
├── middleware.ts                  # ✅ Route protection
├── README.md                      # ✅ Documentation
├── SUPABASE_SETUP.md             # ✅ Database setup guide
└── QUICK_START.md                # ✅ Quick start guide
```

## 🔧 Step-by-Step Deployment

### 1️⃣ Prepare Your Project

1. **Create `.gitignore`** (if not exists):
   ```
   node_modules
   .next
   .env.local
   .env*.local
   *.log
   .DS_Store
   ```

2. **Verify `.env.local` is NOT in Git**:
   - Check `.gitignore` includes `.env.local`
   - Never commit environment variables!

### 2️⃣ Push to GitHub

```bash
# Initialize git (if not already)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Ammad Ali Portfolio"

# Create repository on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/ammad-portfolio.git
git branch -M main
git push -u origin main
```

### 3️⃣ Deploy to Vercel

#### Option A: Via Vercel Dashboard (Recommended)

1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click **"Add New Project"**
4. Import your GitHub repository
5. Configure:
   - **Framework Preset**: Next.js
   - **Root Directory**: `./` (default)
   - **Build Command**: `npm run build` (auto-detected)
   - **Output Directory**: `.next` (auto-detected)

#### Option B: Via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Follow prompts:
# - Link to existing project? No
# - Project name: ammad-portfolio
# - Directory: ./
```

### 4️⃣ Configure Environment Variables in Vercel

**CRITICAL STEP!** Add these in Vercel Dashboard:

1. Go to your project → **Settings** → **Environment Variables**
2. Add:
   ```
   NEXT_PUBLIC_SUPABASE_URL = your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY = your_supabase_anon_key
   ```
3. Select **Production**, **Preview**, and **Development**
4. Click **Save**
5. **Redeploy** your project

### 5️⃣ Verify Deployment

1. Visit your Vercel URL (e.g., `https://ammad-portfolio.vercel.app`)
2. Test all pages:
   - Home page
   - Portfolio slider
   - Admin login
   - Client portal

## 🔐 Security Checklist

- ✅ `.env.local` is in `.gitignore`
- ✅ Environment variables set in Vercel
- ✅ Supabase RLS policies configured
- ✅ Admin routes protected by middleware

## 📝 Post-Deployment

1. **Set up Supabase Database** (if not done):
   - Run SQL from `SUPABASE_SETUP.md`
   - Create admin user

2. **Test Admin Access**:
   - Visit `/admin/login`
   - Sign in with admin credentials
   - Add test project

3. **Custom Domain** (Optional):
   - Vercel → Settings → Domains
   - Add your custom domain

## 🐛 Troubleshooting

### Build Fails
- Check environment variables are set
- Verify all dependencies in `package.json`
- Check build logs in Vercel dashboard

### Database Errors
- Verify Supabase URL and keys
- Check RLS policies
- Ensure tables exist

### 404 Errors
- Verify all routes exist in `src/app/`
- Check middleware configuration

## 📍 Your Project Location

**Local Path**: `C:\Users\DELL 5490\ammad-portfolio`

**Files to Upload**: Everything except `node_modules`, `.next`, and `.env.local`

