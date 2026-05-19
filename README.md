# 🏠 ServiceHub Silchar — Complete Deployment Guide

> **Your complete home services platform for Silchar, Assam — ready to go live!**

---

## 📁 What You Get

```
servicehub-silchar/
├── server.js              ← Main Node.js server
├── package.json           ← Dependencies
├── .env                   ← Config (edit this!)
├── .env.example           ← Reference for env variables
├── models/
│   ├── User.js            ← Customer model
│   ├── Provider.js        ← Provider model
│   └── index.js           ← Admin, Booking, Payment, Review
├── routes/
│   ├── index.js           ← Home, Services, About, Contact
│   ├── auth.js            ← Login, Register, Logout
│   ├── dashboard.js       ← Customer dashboard
│   ├── provider.js        ← Provider dashboard
│   ├── admin.js           ← Admin panel
│   ├── bookings.js        ← Booking flow
│   ├── payments.js        ← Payment flow
│   └── reviews.js         ← Review system
├── views/                 ← EJS HTML templates
├── public/
│   ├── css/style.css      ← All styling
│   └── js/main.js         ← Frontend JS
├── middleware/auth.js     ← Auth guards
└── config/constants.js    ← Silchar areas, services, etc.
```

---

## ⚡ Quick Start (Run Locally)

```bash
# 1. Install dependencies
npm install

# 2. Make sure MongoDB is running
mongod

# 3. Copy environment file
cp .env.example .env
# Edit .env with your settings

# 4. Start the server
npm start
# OR for development with auto-reload:
npm run dev

# 5. Open browser
# http://localhost:3000
```

---

## 🔑 Default Login Credentials

| Role       | Email                    | Password    |
|------------|--------------------------|-------------|
| 👤 Customer | user@demo.com            | demo123     |
| 🔧 Provider | ratan@pro.com            | pass123     |
| 👑 Admin    | admin@servicehub.in      | admin2024   |

> ⚠️ **Change admin password before going live!**

---

## 🌐 Deploy to the Internet (Go Live!)

### OPTION 1: Railway (Easiest — Free Tier Available) ✅

1. Go to **https://railway.app** → Sign up with GitHub
2. Click **"New Project"** → **"Deploy from GitHub repo"**
3. Upload your code to GitHub first:
   ```bash
   git init
   git add .
   git commit -m "ServiceHub Silchar"
   git remote add origin https://github.com/YOUR_USERNAME/servicehub-silchar.git
   git push -u origin main
   ```
4. In Railway: Select your repo → Auto-deploys!
5. Add **MongoDB** plugin in Railway dashboard
6. Set environment variables in Railway:
   ```
   MONGO_URI = (Railway gives you this automatically)
   SESSION_SECRET = silchar2024SuperSecretKey123456789
   NODE_ENV = production
   ADMIN_EMAIL = admin@yourdomain.com
   ADMIN_PASSWORD = YourSecurePassword123
   ```
7. Railway gives you a free URL like: `servicehub-silchar.up.railway.app`

---

### OPTION 2: Render (Free Tier) ✅

1. Go to **https://render.com** → Sign up
2. Click **"New"** → **"Web Service"**
3. Connect your GitHub repo
4. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
5. Add environment variables (same as above)
6. Free MongoDB: Use **MongoDB Atlas** (see below)
7. Your URL: `servicehub.onrender.com`

---

### OPTION 3: MongoDB Atlas (Free Cloud Database) ✅

1. Go to **https://www.mongodb.com/atlas** → Create free account
2. Create a **free M0 cluster**
3. Set up database user (username + password)
4. Whitelist IP: `0.0.0.0/0` (allows all — OK for start)
5. Click **"Connect"** → **"Connect your application"**
6. Copy the URI: `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/servicehub_silchar`
7. Paste this into your `MONGO_URI` environment variable

---

### OPTION 4: VPS (Full Control — ₹200-500/month)

**Recommended VPS providers in India:**
- **DigitalOcean** — $4/month (cheapest droplet)
- **Hostinger VPS** — ₹299/month
- **Lightsail (AWS)** — $3.50/month

**Deploy on VPS:**
```bash
# SSH into your VPS
ssh root@your-server-ip

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install MongoDB
sudo apt-get install -y mongodb
sudo systemctl start mongodb

# Install PM2 (keeps app running)
npm install -g pm2

# Clone/upload your project
git clone https://github.com/YOUR_USERNAME/servicehub-silchar.git
cd servicehub-silchar
npm install
cp .env.example .env
nano .env  # Edit your config

# Start with PM2
pm2 start server.js --name "servicehub"
pm2 startup  # Auto-start on reboot
pm2 save
```

---

## 🌍 Get a Domain Name

**Recommended domain registrars:**
- **GoDaddy India** — https://godaddy.com/in (₹500-1000/year)
- **BigRock** — https://bigrock.in (₹400-800/year)
- **Namecheap** — https://namecheap.com ($8-12/year)

**Suggested domain names:**
- `servicehubsilchar.com`
- `silcharhomeservices.com`
- `barakvalleyservices.in`
- `silcharservicehub.in`

**Connect domain to Railway/Render:**
1. In Railway/Render dashboard → "Custom Domain" → Add your domain
2. In your domain registrar → DNS settings → Add CNAME record:
   - **Name:** `@` or `www`
   - **Value:** your-app.railway.app or your-app.onrender.com
3. Wait 10-30 minutes for DNS propagation

---

## 🔒 SSL Certificate (HTTPS) — FREE

Railway and Render give you **free SSL automatically**.

For VPS, use **Let's Encrypt (Certbot):**
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

---

## 📱 WhatsApp Business Integration (Optional)

Add WhatsApp booking button to your site:
```javascript
// In your EJS templates, add:
<a href="https://wa.me/919435011111?text=I want to book a service" 
   class="whatsapp-btn">
  💬 Book via WhatsApp
</a>
```

---

## 📊 Analytics (Free)

Add **Google Analytics** to track visitors:
1. Go to https://analytics.google.com
2. Create property → Get tracking ID
3. Add to your `views/partials/head.ejs`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
```

---

## 💰 How to Make Money with ServiceHub

### Revenue Model 1: Commission per Booking
- Charge providers 10-15% commission per completed job
- ₹350 plumbing job → ₹35-50 commission to you

### Revenue Model 2: Provider Subscription
- ₹299/month per provider to be listed
- 14 providers = ₹4,186/month

### Revenue Model 3: Featured Listings
- Charge ₹500/month for "Featured" badge and top placement

### Revenue Model 4: Convenience Fee
- Charge customers ₹20-30 platform fee per booking

---

## 🛠 Admin Features

Login at `/auth/login` with admin credentials:

- **View all users** — activate/deactivate accounts
- **Manage providers** — approve, deactivate, monitor ratings
- **All bookings** — view status, force-complete if needed
- **Payment records** — full transaction history
- **Reviews** — moderate customer reviews

---

## 📞 Support

For any issues deploying your ServiceHub:
- Email: silchar@servicehub.in
- Emergency: +91 94350 11111

---

## 🎯 Quick Checklist Before Going Live

- [ ] Changed admin password in `.env`
- [ ] Set strong `SESSION_SECRET`
- [ ] Connected MongoDB Atlas (production DB)
- [ ] Bought domain name
- [ ] SSL certificate active (HTTPS)
- [ ] Tested all features locally
- [ ] Added your real phone number and email in `config/constants.js`
- [ ] Updated `APP_INFO` in `config/constants.js` with your details

---

**Built for Silchar, Assam 🇮🇳 | ServiceHub © 2024**
