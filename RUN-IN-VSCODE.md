# Run Ledgerly in VS Code

## 1. Install the prerequisites
Install **Node.js 22 LTS or newer** from https://nodejs.org and **Visual Studio Code** from https://code.visualstudio.com.

## 2. Open the project
Extract this ZIP first. In VS Code, choose **File → Open Folder** and open the extracted `ledgerly-source` folder containing `package.json`.

## 3. Install packages
Choose **Terminal → New Terminal**, then run:

```sh
npm install
```

This downloads the libraries; an internet connection is required. The included `.npmrc` file avoids the npm error `Cannot read properties of null (reading 'edgesOut')`. If you still see it, run `npm install --legacy-peer-deps`.

## 4. Start the website

```sh
npm run dev -- --host 127.0.0.1 --port 8080
```

Open **http://127.0.0.1:8080** in your browser. If that port is busy, use the address printed in the terminal instead. Keep the terminal running. Press **Ctrl+C** to stop it.

Alternatively, with Bun installed, use `bun install` and `bun run dev -- --host 127.0.0.1 --port 8080`.

## 5. Accounts and online data
The included `.env` contains only this project's public browser configuration. The local website connects to the **same Lovable Cloud accounts and finances** as the hosted project; it is not a separate offline database. Changes made locally affect those same accounts.

Registration, email/password sign-in, profiles, transactions, budgets, and goals require internet access. New registrations require email confirmation.

For confirmation and password-reset links to return to your local website, open this project in Lovable and go to **More → Users → Auth settings → Advanced → Redirect URLs**, then add:

```
http://127.0.0.1:8080/**
```

Use `127.0.0.1`, not `localhost`, for this setting. If you choose another port, allow that port instead. Without this setting, email links may return to the hosted website.

Google and Lovable sign-in use Lovable's hosted sign-in service and are not verified for a standalone local origin. Use email/password locally; use the hosted website for social sign-in.

The ZIP includes all application source, styles, tests, configuration, and the database schema migration. It does **not** include private service keys, user accounts, financial records, or installed packages. The schema is already applied to the connected Cloud project; do not reapply it simply to run locally.

## Useful commands

```sh
npm test
```

Run the included tests.

## Main code
- `src/routes/auth.tsx`: registration and login
- `src/routes/reset-password.tsx`: password recovery
- `src/routes/_authenticated/dashboard.tsx`: finance dashboard
- `src/routes/_authenticated/profile.tsx`: profile page
- `src/lib/finance.ts`: account finance reads and changes
- `src/styles.css`: website styling
- `drizzle/migrations/`: database schema

Save changes in VS Code to update the running local website. This download does not automatically sync your local changes back to Lovable.

## 6. Google and Lovable sign-in
**Continue with Google** and **Continue with Lovable** only work on the hosted website: https://income-outflow-garden.lovable.app
On your computer they would open a page that doesn't exist (a 404 error), so the local website shows a message instead. Locally, use **email and password**.
An account created with Google has no password. To use it locally, tap **Forgot password?** on the sign-in page and set one.
