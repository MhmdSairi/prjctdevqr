<div align="center">

# 📷 TG QR Bot

**Generate beautiful QR codes and decode them from images — right in Telegram**

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Lord1Egypt/TG-QR-Bot&env=BOT_TOKEN&envDescription=BOT_TOKEN%20is%20required.%20No%20additional%20API%20keys%20needed.&envLink=https%3A//github.com/Lord1Egypt/TG-QR-Bot%23configuration&project-name=tg-qr-bot&repository-name=tg-qr-bot)

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python)](https://github.com/Lord1Egypt/TG-QR-Bot)
[![qrcode](https://img.shields.io/badge/qrcode-Powered-000000)](https://github.com/Lord1Egypt/TG-QR-Bot)
[![Vercel](https://img.shields.io/badge/Vercel-Deploy-000000?logo=vercel)](https://github.com/Lord1Egypt/TG-QR-Bot)

</div>

---

## ✨ Features

| Feature | Details |
|---------|---------|
| 📷 QR Generation | High-quality PNG QR codes for any text or URL |
| 🎨 Custom Colors | Colored QR codes with custom foreground/background |
| 🔍 QR Decoding | Send any photo with a QR code to decode it |
| 🔗 URL QR | Perfect for sharing links |
| 📶 WiFi QR | Generate WiFi connection QR codes |

---

## 🚀 One-Click Deploy

> Click the button — Vercel will ask for your configuration, then deploy instantly.

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Lord1Egypt/TG-QR-Bot&env=BOT_TOKEN&envDescription=BOT_TOKEN%20is%20required.%20No%20additional%20API%20keys%20needed.&envLink=https%3A//github.com/Lord1Egypt/TG-QR-Bot%23configuration&project-name=tg-qr-bot&repository-name=tg-qr-bot)

After deploying, visit `https://your-app.vercel.app` to see the setup wizard and register your Telegram webhook.

---

## 🤖 Commands

| Command | Description |
|---------|-------------|
| `/start` | Welcome message |
| `/qr `<text>`` | Generate a QR code |
| `/qrcolor `<fg> <bg> <text>`` | Colored QR code |
| `Send a photo` | Decode QR code from image automatically |

---

## ⚙️ Configuration

| Variable | Description | Required |
|----------|-------------|----------|
| `BOT_TOKEN` | Your token from @BotFather | ✅ REQUIRED |

### Getting your Bot Token
1. Open Telegram → start a chat with [@BotFather](https://t.me/BotFather)
2. Send `/newbot` and follow the prompts
3. Copy the token (format: `123456:ABC-DEF1234...`)

---

## 🛠️ Manual Deploy

```bash
git clone https://github.com/Lord1Egypt/TG-QR-Bot
cd TG-QR-Bot
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your tokens
```

Deploy with Vercel CLI:
```bash
npm i -g vercel
vercel --prod
```

Then visit `https://your-app.vercel.app` → click **Set Webhook**.

---

## 📁 Project Structure

```
TG-QR-Bot/
├── api/
│   ├── __init__.py
│   └── index.py       # Flask webhook handler + setup page
├── requirements.txt
├── runtime.txt        # python-3.11
├── vercel.json        # Vercel build config
└── .env.example
```

---

## ⚠️ Notes

QR decoding is powered by qrserver.com's free API. QR codes are generated entirely server-side.

---

<div align="center">

Made with ❤️ by [Lord1Egypt](https://github.com/Lord1Egypt)

⭐ If this bot helped you, star the repo!

</div>
