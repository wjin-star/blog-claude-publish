# Team Setup Guide — Monte Carlo WordPress Agent

Follow these steps to get the WordPress agent running on your machine.

---

## 1. Install Claude Code
If you haven't already, install Claude Code and sign in with your Monte Carlo Claude for Teams account.

## 2. Clone the repository
```bash
git clone [repo-url]
cd Website
```

## 3. Set up your credentials
```bash
cp .env.template .env
```

Open `.env` and fill in your personal WordPress credentials:

```
WP_URL=https://montecarlodata.com
WP_USERNAME=your-wp-username
WP_APP_PASSWORD=your-app-password
```

### How to get your WordPress Application Password
1. Log in to [montecarlodata.com/wp-admin](https://www.montecarlodata.com/wp-admin)
2. Go to **Users → Profile**
3. Scroll down to **Application Passwords**
4. Enter a name (e.g. "Claude Agent") and click **Add New Application Password**
5. Copy the generated password and paste it into your `.env` file

> ⚠️ Your `.env` file is excluded from git and will never be committed. Keep your app password private.

## 4. Open the project in Claude Code
Open the `Website` folder in Claude Code. The agent context loads automatically — you'll see the WordPress agent instructions ready to use.

## 5. Verify your connection
Ask Claude: *"Test my WordPress connection"*

A successful connection returns your WordPress user profile. If you get a 401 error, double-check that your username and app password are correct.

---

## What you can do
See `CLAUDE.md` for the full list of available commands and default behaviors.
