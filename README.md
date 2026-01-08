# 2026 Marketing Events Calendar

A collaborative, real-time marketing events calendar for 2026, built with HTML, CSS, JavaScript, and Supabase.

## Features

-   **Calendar View**: Visual overview of events by month.
-   **List View**: Detailed list of all events.
-   **Dashboard**: High-level stats on budget, ROI, and event types.
-   **Real-time Collaboration**: Updates appear instantly for all users (powered by Supabase).
-   **Filtering & Sorting**: Filter by type, vertical, cost, and more.
-   **Dark Mode**: Toggle between light and dark themes.

## Setup & Installation

### 1. Prerequisites
-   A [Supabase](https://supabase.com) account.
-   A [Vercel](https://vercel.com) account (for deployment).

### 2. Supabase Setup
1.  Create a new project in Supabase.
2.  Go to the **SQL Editor** and run the script found in `schema.sql` (or provided in the documentation).
3.  **Important**: Ensure Row Level Security (RLS) policies are set to allow access (for this public demo).
4.  Get your **Project URL** and **Anon Key** from Project Settings -> API.

### 3. Local Development
1.  Clone this repository.
2.  Open `index.html`.
3.  Replace the `SUPABASE_URL` and `SUPABASE_ANON_KEY` constants with your actual credentials (if not already done).
4.  Open `index.html` in your browser.

## Deployment

### Deploy to Vercel
1.  Push this code to a GitHub repository.
2.  Go to [Vercel](https://vercel.com) and click **"Add New..."** -> **"Project"**.
3.  Import your GitHub repository.
4.  Vercel will automatically detect the static site.
5.  Click **Deploy**.

## Data Management
-   **Seed Data**: Open the browser console and run `app.seedEvents()` to populate the database with sample 2026 events.
-   **Clear Data**: Run `app.clearAllEvents()` to wipe the database.
