<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Online Edu Live - Ta'lim Platformasi CRM

Zamonaviy onlayn ta'lim platformasi uchun CRM tizimi. React, TypeScript va Vite bilan qurilgan.

## 🌐 Live Demo

> **Coming Soon:** Vercel'ga deploy qilingandan keyin bu yerda live demo linki bo'ladi.

## 🎭 Demo Credentials

Prezentatsiya uchun quyidagi hisoblardan foydalaning:

- **Admin:** `admin@edu.com` (parol kerak emas)
- **Teacher:** `teacher@edu.com` (parol kerak emas)
- **Student:** `student@edu.com` (parol kerak emas)

## ✨ Xususiyatlar

- 🎓 **3 Rol:** Admin, Teacher, Student
- 📚 **Kurslar va Guruhlar** boshqaruvi
- 💰 **To'lovlar** tizimi
- 📅 **Dars Jadvali**
- 💬 **Guruh Chat** funksiyasi
- 📊 **Statistika** va hisobotlar

## 🚀 Run Locally

**Prerequisites:** Node.js 18+

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key

3. Run the app:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:5173](http://localhost:5173) in your browser

## 📦 Build for Production

```bash
npm run build
npm run preview
```

## 🚀 Deploy to Vercel

Batafsil deployment qo'llanmasi uchun [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) ga qarang.

### Tez Deploy (3 usul):

**1. GitHub orqali (Tavsiya):**
- GitHub'ga push qiling
- Vercel'da "Import Project" qiling
- Auto-deploy ishlaydi

**2. Vercel CLI:**
```bash
npm install -g vercel
vercel
```

**3. Drag & Drop:**
- `npm run build` qiling
- `dist` papkasini [vercel.com/new](https://vercel.com/new) ga drag qiling

## 🛠️ Tech Stack

- **Frontend:** React 18, TypeScript
- **Build Tool:** Vite 5
- **Styling:** Tailwind CSS
- **Routing:** React Router DOM
- **Charts:** Recharts
- **Icons:** Lucide React

## 📝 Note

Hozirda bu demo versiya bo'lib, mock data bilan ishlaydi. Backend integratsiyasi rejalashtirilgan.

## 📄 License

MIT
