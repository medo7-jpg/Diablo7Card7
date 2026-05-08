# 🃏 Diablo7Card

لعبة UNO أونلاين كاملة مبنية بـ HTML + Firebase Realtime Database

## ✅ المميزات
- 🤖 ضد AI (سهل / متوسط / صعب)
- 👥 محلي — لاعبين على نفس الجهاز
- 🌐 **أونلاين حقيقي** عبر Firebase (لاعبين من أجهزة مختلفة)
- 💰 نظام رهان بين اللاعبين
- 🏆 لوحة شرف عالمية
- ⚔️ مهمات يومية وأسبوعية
- 🛒 متجر سكنات وأفاتارات
- 💬 شات داخل اللعبة

## 🚀 الرفع على Vercel

### الخطوات:
1. افتح [firebase.google.com](https://firebase.google.com) وأنشئ مشروع جديد
2. فعّل **Realtime Database** (ابدأ بـ test mode)
3. انسخ إعدادات Firebase وحطها في `index.html`
4. ارفع الملفات على GitHub
5. اربط GitHub بـ Vercel — هيشتغل تلقائياً!

## 📁 هيكل المشروع
```
diablo7card/
├── index.html      ← اللعبة كلها (ملف واحد)
├── vercel.json     ← إعدادات Vercel
└── README.md       ← هذا الملف
```

## 🔥 Firebase Setup

في `index.html`، ابحث عن هذا الجزء واستبدله بإعداداتك:

```javascript
const firebaseConfig = {
  apiKey:            "AIzaSy___YOUR_API_KEY___",
  authDomain:        "your-project.firebaseapp.com",
  databaseURL:       "https://your-project-default-rtdb.firebaseio.com",
  projectId:         "your-project",
  storageBucket:     "your-project.appspot.com",
  messagingSenderId: "000000000000",
  appId:             "1:000000000000:web:xxxxxxxxxxxxxxxx"
};
```

## 🔒 Firebase Rules (Realtime Database)

في Firebase Console → Realtime Database → Rules:

```json
{
  "rules": {
    "rooms": {
      ".read": "auth != null",
      ".write": "auth != null",
      "$roomId": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    },
    "leaderboard": {
      ".read": true,
      ".write": "auth != null"
    }
  }
}
```

## 📝 ملاحظات
- اللعبة **لا تحتاج** package.json أو Node.js أو أي build step
- كل البيانات المحلية (حسابات، عملات) محفوظة في localStorage
- الأونلاين يستخدم Firebase Realtime Database فقط
