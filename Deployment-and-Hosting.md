# Production Deployment & Hosting Guide 

## **Jai Hind!**

This guide provides step-by-step instructions on how to successfully deploy your unit's Cadet Management System to the live internet. 

We will use two modern, high-performance platforms:
1. **Supabase**: To host your live PostgreSQL Database, Authentication, and Storage (for profile photos and certificates).
2. **Vercel**: To host your Next.js frontend code and Server Actions.

Both of these platforms offer generous **Free Tiers** that are more than sufficient to handle the traffic of a single NCC Battalion (1,000+ cadets).

---

## ️ Phase 1: Configuring Supabase (Your Backend)

Your production application needs a secure, live database to store cadet records and handle logins.

### 1. Create a New Project
1. Go to **[Supabase](https://supabase.com/dashboard/sign-up)** and sign in.
2. Click **New Project** and select your organization.
3. Name your project (e.g., `ncc-rgu-production`).
4. Generate a strong Database Password and save it somewhere extremely safe (you will not be able to see it again).
5. Select a region closest to your college (e.g., `South Asia (Mumbai)` for India) for the lowest latency.
6. Click **Create new project**. *(It will take a few minutes to provision the database).*

### 2. Run the SQL Migrations
You need to tell Supabase how to structure your tables (Cadets, Attendance, etc.) and apply the Row-Level Security (RLS) policies.
1. In your Supabase Dashboard, click on the **SQL Editor** (the terminal icon on the left sidebar).
2. Click **New Query**.
3. Open your project's codebase and navigate to the `supabase/migrations/` folder.
4. Copy the entire contents of the latest `.sql` file (which contains all tables and RLS policies).
5. Paste it into the Supabase SQL Editor and click **Run**.
6. Check your **Table Editor** menu; you should now see `cadets`, `attendance`, `activity_log`, etc.

### 3. Configure the Storage Bucket
The application allows cadets to upload profile pictures and digital certificates.
1. Go to **Storage** in the left sidebar.
2. Click **New Bucket**.
3. Name the bucket exactly **`cadet-documents`** (this exact name is hardcoded in the app; if you change it, uploads will fail).
4. Make the bucket **Public** (so the app can display profile pictures).
5. Click **Save**.

### 4. Gather Your API Keys
You need to connect your frontend to this specific database.
1. Go to **Project Settings** (the gear icon at the bottom left) > **API**.
2. Under **Project URL**, copy the `URL`.
3. Under **Project API Keys**, copy the `anon` `public` key.
4. Keep this page open; you will paste these into Vercel shortly.

---

##  Phase 2: Deploying to Vercel (Your Frontend)

Vercel is the creator of Next.js and provides the easiest, fastest way to host your application.

### 1. Import Your GitHub Repository
1. Go to **[Vercel](https://vercel.com/signup)** and sign up using your GitHub account.
2. Click **Add New** > **Project**.
3. Vercel will list your personal GitHub repositories. Find your forked `RGU-NCC-Web-Application` repository and click **Import**.
4. Leave the Framework Preset as **Next.js** and the Root Directory as `./`.



### 2. Configure Environment Variables
This is the most critical step. If you skip this, your deployed app will crash immediately because it won't know where the database is.
1. Expand the **Environment Variables** tab.
2. Add the keys you copied from Supabase earlier:
   - **Name:** `NEXT_PUBLIC_SUPABASE_URL` | **Value:** *[Paste your Supabase URL]*
   - **Name:** `NEXT_PUBLIC_SUPABASE_ANON_KEY` | **Value:** *[Paste your Supabase Anon Key]*
3. Click **Add** for each one.

### 3. Click Deploy!
1. Click the big blue **Deploy** button. 
2. Vercel will now automatically build your application. It installs the NPM packages, runs the build command, and checks for errors. This takes about 1-2 minutes.
3. Once finished, you will see a screen celebrating your successful deployment!
4. Click **Continue to Dashboard** and then click the generated Vercel domain link (e.g., `ncc-rgu-app.vercel.app`) to see your live application!

---

##  Phase 3: Continuous Integration (Auto-Deploy)

Because your Vercel project is now directly linked to your GitHub repository, **every time you push new code to your `main` branch on GitHub, Vercel will automatically trigger a new deployment.** 

You don't need to manually click deploy ever again! Just write code, commit, push, and watch your live site update seamlessly within minutes.

### Setting Up a Custom Domain (Optional)
Vercel gives you a free `.vercel.app` domain. If your unit has its own custom domain (e.g., `rguncc.in`), you can map it for free.
1. In your Vercel Dashboard, go to your project's **Settings** > **Domains**.
2. Type in your custom domain and click **Add**.
3. Vercel will provide you with DNS records (like CNAME or A records).
4. Go to your domain provider (e.g., GoDaddy, Namecheap) and add those records to your DNS settings. Vercel will automatically generate a free SSL certificate for you.

---

### Need Help?

If you encounter any issues during the deployment process, please check the [Troubleshooting and FAQ](Troubleshooting-and-FAQ.md) first. If you still need assistance, you can [Report Issue to Author](https://github.com/CaptainCheetah978/RGU-NCC-Web-Application/security/advisories/new) directly.
