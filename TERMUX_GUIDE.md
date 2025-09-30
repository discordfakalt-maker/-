# 📱 PLUTOBOT - Termux Setup Guide

## 🚀 Run PLUTOBOT on Your Android Phone 24/7

This guide will help you run PLUTOBOT on your Android device using Termux.

---

## 📦 Step 1: Install Termux

Download Termux from **F-Droid** (NOT from Play Store):
- 🔗 **Link**: https://f-droid.org/en/packages/com.termux/

---

## 🔧 Step 2: Setup Termux Environment

Open Termux and run these commands:

### Update Packages
```bash
pkg update && pkg upgrade -y
```

### Install Required Tools
```bash
pkg install nodejs-lts git -y
```

### Enable Storage Access
```bash
termux-setup-storage
```

---

## 📥 Step 3: Download PLUTOBOT

### Clone the Repository
```bash
git clone <your-repo-url>
cd plutobot
```

### Install Dependencies
```bash
npm install
```

---

## ⚡ Step 4: Run the Bot

### First Time Setup
```bash
node index.js
```

Scan the QR code with WhatsApp to connect.

---

## 🔄 Step 5: Keep Bot Running 24/7

### Install PM2 (Process Manager)
```bash
npm install -g pm2
```

### Start Bot with PM2
```bash
pm2 start index.js --name plutobot
pm2 save
pm2 startup
```

---

## 📝 Useful PM2 Commands

```bash
pm2 status              # Check bot status
pm2 logs plutobot       # View bot logs
pm2 restart plutobot    # Restart the bot
pm2 stop plutobot       # Stop the bot
pm2 delete plutobot     # Remove from PM2
```

---

## 🎯 All PLUTOBOT Commands

### 💎 SISTEMA (System Commands)
- `/menu` - Commands menu
- `/ping` - Connection test
- `/info` - Bot information
- `/stato` - System status
- `/uptime` - Active time
- `/versione` - Bot version

### 🎮 COLE COMMANDS (Fun & Games)
- `/8ball` - Magic 8 Ball
- `/fortune` - Fortune teller
- `/roast` - Get roasted!
- `/compliment` - Get a compliment
- `/meme` - Generate meme text
- `/ascii` - ASCII art generator
- `/dice` - Roll the dice
- `/flip` - Flip a coin
- `/rps` - Rock Paper Scissors
- `/quote` - Random quote

### 🔥 CYBER SECURITY
- `/whois` - WHOIS lookup
- `/headers` - HTTP headers
- `/ssl` - SSL verification
- `/dns` - DNS records
- `/subdomains` - Enumerate subdomains
- `/ports` - Port scanning
- `/robots` - robots.txt check
- `/sitemap` - Sitemap search
- `/tech` - Technology detection
- `/redirect` - Redirect analysis
- `/cookies` - Cookie analysis
- `/csp` - CSP verification
- `/cors` - CORS verification
- `/sqli` - SQL injection test
- `/xss` - XSS scanner
- `/lfi` - LFI test
- `/directory` - Directory listing
- `/backup` - Backup files search
- `/admin` - Admin panel search
- `/git` - .git exposure check

### 🛠️ UTILITÀ (Utilities)
- `/ip` - IP address info
- `/sito` - Website analysis
- `/password` - Password generator
- `/ora` - Current time
- `/base64` - Base64 encoding
- `/hash` - Hash calculation
- `/wiki` - Wikipedia search
- `/meteo` - Weather forecast
- `/crypto` - Crypto prices

---

## 💡 Pro Tips

### Keep Phone Awake
```bash
pkg install termux-wake-lock
termux-wake-lock
```

### Auto-start on Boot
Add to `~/.bashrc`:
```bash
pm2 resurrect
```

### Check Memory Usage
```bash
pm2 monit
```

### Update Bot
```bash
cd plutobot
git pull
npm install
pm2 restart plutobot
```

---

## 🔋 Battery Optimization

1. **Disable battery optimization** for Termux in Android settings
2. **Keep phone charging** or use a power bank
3. **Use Wake Lock** to prevent sleep:
   ```bash
   termux-wake-lock
   ```

---

## 🆘 Troubleshooting

### Bot Not Starting?
```bash
pm2 logs plutobot  # Check error logs
```

### Out of Memory?
```bash
pm2 restart plutobot --max-memory-restart 200M
```

### Connection Issues?
- Check internet connection
- Restart Termux
- Re-scan QR code

---

## 🌟 Features

✅ **45+ Commands**
✅ **Cole Commands** - Unique fun games
✅ **ASCII Art Generator**
✅ **Cyber Security Tools**
✅ **24/7 Mobile Operation**

---

## 💎 Credits

**Powered by X, Mario, Davide, Noah**

---

🔥 PLUTOBOT - The Most Unique WhatsApp Bot 🌑
