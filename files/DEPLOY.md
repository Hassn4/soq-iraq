# 🛒 سوق العراق - Deployment Guide

## Your Project Structure
```
soq-project/
├── public/
│   └── soq.html        ← Your website
├── server.js           ← Backend (login/register API)
├── package.json
├── .gitignore
└── .env.example        ← Copy this to .env and fill in your values
```

---

## STEP 1 — Set Up MongoDB Atlas (Free)

1. Go to https://mongodb.com/atlas and create a free account
2. Create a **Free Cluster** (M0 - Free tier)
3. Click **Database Access** → Add New User
   - Username: `soquser`
   - Password: choose a strong password (save it!)
   - Role: Read and Write to any database
4. Click **Network Access** → Add IP Address → Allow Access from Anywhere (`0.0.0.0/0`)
5. Click **Connect** on your cluster → **Connect your application**
6. Copy the connection string, it looks like:
   ```
   mongodb+srv://soquser:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/
   ```
7. Add `/soq_iraq` at the end:
   ```
   mongodb+srv://soquser:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/soq_iraq
   ```

---

## STEP 2 — Push to GitHub

1. Create a new repo at https://github.com/new (name it `soq-iraq`)
2. In your project folder, open terminal and run:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/soq-iraq.git
git push -u origin main
```

---

## STEP 3 — Deploy on Render

1. Go to https://render.com and sign in
2. Click **New** → **Web Service**
3. Connect your GitHub repo (`soq-iraq`)
4. Fill in these settings:
   - **Name**: soq-iraq
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Instance Type**: Free

5. Click **Environment** tab and add these variables:
   ```
   MONGODB_URI = mongodb+srv://soquser:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/soq_iraq
   JWT_SECRET  = some_random_secret_string_like_abc123xyz789!@#
   ```

6. Click **Create Web Service** and wait ~2 minutes for deploy

7. Render gives you a URL like: `https://soq-iraq.onrender.com`

---

## STEP 4 — Open Your Site

Your site will be at:
```
https://soq-iraq.onrender.com/soq.html
```

Users can now:
- ✅ Register with email + password (password is encrypted)
- ✅ Login and see their name in the header
- ✅ Stay logged in when they come back (token saved)
- ✅ Logout

---

## ⚠️ Important Notes

- The free Render plan **sleeps after 15 minutes** of inactivity — first load may take 30 seconds
- Never commit your `.env` file to GitHub (it's in .gitignore already)
- Your JWT_SECRET should be random and long — just mash your keyboard!

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| "Cannot connect to MongoDB" | Check your MONGODB_URI and that 0.0.0.0/0 is whitelisted |
| "Invalid token" on login | Make sure JWT_SECRET is set in Render environment |
| Site loads but API fails | Check Render logs for errors |
