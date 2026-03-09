# Local Development, Forking, & Cloning Guide 

## **Jai Hind!**

Welcome! Whether you are a student making your first contribution, an ANO from another unit looking to adopt this system, or a senior developer debugging a complex issue, this guide covers everything you need to get your own local version of the NCC Cadet Management System up and running.

---

##  A Note on Branding & White-Labeling

When you fork or clone this repository, you will notice that it comes fully styled with the **RGU (Rajiv Gandhi University) NCC** branding and logos. 

**This is intentional.** It serves two purposes:
1. **A Non-Invasive Watermark:** It credits the original creators and demonstrates exactly what the system looks like when fully deployed. 
2. **A Visual Template:** Seeing a fully branded interface makes it much easier to understand how to customize it. 

### How to White-Label for Your Unit
To customize the application for your own college or battalion, you don't need to rebuild the UI. Simply:
- Replace the images in the `public/` directory (e.g., `ncc-logo.png`) with your own unit's logo, keeping the exact same file names and dimensions.
- Use your code editor's global "Find and Replace" tool to search for terms like `"RGU"` or `"30 Assam Bn"` and replace them with your own unit's details.

---

## ️ Prerequisites

Before you start, ensure you have the following installed on your machine:
1. **[Git](https://git-scm.com/downloads)**: For version control.
2. **[Node.js](https://nodejs.org/en/download)** (v18 or higher): The JavaScript runtime environment.
3. **[npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)** (comes with Node.js): The package manager we use.
4. **Code Editor**: We recommend **[Visual Studio Code](https://code.visualstudio.com/)**.
5. **[Supabase Account](https://supabase.com/dashboard/sign-up)**: Required for your backend database and authentication.

---

##  Step 1: Forking the Repository (For Contributors)

If you plan to contribute code back to the main project (e.g., fixing a bug or adding a feature), you should **Fork** the repository instead of just cloning it directly. A fork is your own personal copy of the project hosted on your GitHub account.

1. Navigate to the main [RGU-NCC-Web-Application repository](https://github.com/CaptainCheetah978/RGU-NCC-Web-Application) on GitHub.
2. In the top-right corner of the page, click the **Fork** button.
3. Select your GitHub account as the destination.

>  **Official GitHub Documentation:** To learn more about how forks work, read the exact GitHub guide on **[Forking a Repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo)**.

---

##  Step 2: Cloning the Repository

Once you have your fork (or if you just want to run the app on your machine without contributing back), you need to clone it to your local machine.

1. Open your terminal or command prompt.
2. Navigate to the folder where you want the project to live:
   ```bash
   cd path/to/your/folder
   ```
3. Copy the clone URL from your GitHub fork (click the green "Code" button and copy the HTTPS or SSH link).
4. Run the clone command:
   ```bash
   git clone https://github.com/YOUR-USERNAME/RGU-NCC-Web-Application.git
   ```
5. Move into the project directory:
   ```bash
   cd RGU-NCC-Web-Application
   ```

>  **Official GitHub Documentation:** Check out the exact GitHub guide on **[Cloning a Repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)**.

---

##  Step 3: Installing Dependencies

The project relies on various libraries (like Next.js, React, Tailwind CSS, etc.). We need to download them locally.

1. Ensure you are in the project root directory (`RGU-NCC-Web-Application`).
2. Run the following command:
   ```bash
   npm install
   ```
   *This process might take a minute or two as it securely downloads the `node_modules` folder.*

---

## ️ Step 4: Setting Up Your Local Database (Supabase)

The RGU application uses Supabase for its PostgreSQL database, Authentication, and Storage. Because the original RGU database is strictly private and protected, **you must set up your own Supabase instance** to develop locally.

1. Go to [Supabase](https://supabase.com/) and create a new project.
2. Navigate to your project's **Project Settings > API**. You will need these keys shortly.
3. **Database Schema:** We have provided all the necessary SQL schemas and row-level security policies. Navigate to the **SQL Editor** in your Supabase dashboard and run the `.sql` migration files located in the `supabase/migrations/` folder of this repository. This will instantly build the exact tables (Cadets, Attendance, etc.) that the app needs.

---

##  Step 5: Configuring Environment Variables

Your local app needs to know how to securely connect to your new Supabase database.

1. In the root directory of your project, locate the file named `.env.example` (if available) or create a new file specifically named `.env.local`.
2. Open `.env.local` in your code editor and add your Supabase credentials. It should look like this:

   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key # Optional: only needed for server-side admin actions
   ```
   *(Replace the placeholder values with the actual keys from your Supabase API settings).*

> ️ **SECURITY WARNING:** Never commit your `.env.local` file to GitHub! It contains your database passwords. We have already listed it in our `.gitignore` to protect your secrets, but always double-check.

---

##  Step 6: Running the Development Server

You're now ready to launch the app locally!

1. In your terminal, ensure you are in the project root.
2. Start the Next.js development server by running:
   ```bash
   npm run dev
   ```
3. Open your web browser and navigate exactly to **`http://localhost:3000`**.
4. You should see the login portal of the application running locally! Because of Hot Module Replacement (HMR), any changes you make in your code editor will automatically hot-reload in your browser.

---

##  Step 7: Making Changes & Branching

If you are developing a new feature or fixing a bug, **never work directly on the `main` branch.**

1. Create a new branch with a descriptive name:
   ```bash
   git checkout -b feature/add-new-dashboard-chart
   ```
   *(Use prefixes like `feature/`, `bugfix/`, or `docs/`)*
2. Make your code changes in your preferred editor.
3. Once you are happy with your changes, stage and commit them:
   ```bash
   git add .
   git commit -m "feat: added a new charts module to the dashboard"
   ```
   *Note: We highly encourage following **[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)** for a clean, readable repository history.*

---

##  Step 8: Syncing & Creating a Pull Request (PR)

If you want your feature included in the official RGU application, you need to submit a Pull Request.

1. **Push your branch** to your forked repository:
   ```bash
   git push origin feature/add-new-dashboard-chart
   ```
2. Go to the original **[RGU-NCC-Web-Application repository](https://github.com/CaptainCheetah978/RGU-NCC-Web-Application)** on GitHub.
3. You should see a green banner asking to "Compare & pull request". Click it.
4. Give your PR a clear title and description explaining what you added or fixed.
5. Click **Create pull request**.

>  **Official GitHub Documentation:** Review the exact GitHub guide on **[Creating a Pull Request from a Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)**.

---

###  Need Help?

If you run into issues with your local environment, database setup, or dependency errors, please check the **[Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)** page first. 

If your issue persists, please [Report Issue to Author](https://github.com/CaptainCheetah978/RGU-NCC-Web-Application/security/advisories/new) directly.
