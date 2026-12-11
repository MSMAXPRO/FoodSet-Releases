<div align="center">

# 🥗 FoodSet — Best Diet Plan (v1.1.0)

**A clean, bilingual (English & हिन्दी) nutrition and diet planning web application — built to work seamlessly alongside the FoodSet Android app.**

[![Version](https://img.shields.io/badge/Version-v1.1.0-e60000?style=for-the-badge)](https://foodset.teamcargo.me/)
[![Live Website](https://img.shields.io/badge/Live%20Website-foodset.teamcargo.me-16a34a?style=for-the-badge&logo=googlechrome&logoColor=white)](https://foodset.teamcargo.me/)
[![Android APK](https://img.shields.io/badge/Android%20APK-Download%20Latest-22c55e?style=for-the-badge&logo=android&logoColor=white)](https://github.com/MSMAXPRO/FoodSet-Releases/releases/latest/download/FoodSet.apk)

[![React](https://img.shields.io/badge/React-18.3-0ea5e9?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-f59e0b?style=for-the-badge&logo=firebase&logoColor=white)](https://firebase.google.com/)
[![Vercel](https://img.shields.io/badge/Hosted%20on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![Languages](https://img.shields.io/badge/Languages-English%20%7C%20%E0%A4%B9%E0%A4%BF%E0%A4%A8%E0%A5%8D%E0%A4%A6%E0%A5%80-7c3aed?style=for-the-badge)](#)

[🌐 Open Web App](https://foodset.teamcargo.me/) • [📲 Download Android APK](https://github.com/MSMAXPRO/FoodSet-Releases/releases/latest/download/FoodSet.apk) • [📖 About](https://foodset.teamcargo.me/about) • [❓ Help](https://foodset.teamcargo.me/help) • [✉️ Contact](https://foodset.teamcargo.me/contact) • [🔒 Privacy](https://foodset.teamcargo.me/privacy)

</div>

---

## 🌟 About FoodSet

**FoodSet** is a simple, goal-focused diet planner and nutrition tracker designed for everyday people—whether your goal is **Weight Loss**, **Weight Gain**, **Muscle Build**, or **Maintain Weight**.

Instead of overwhelming you with complicated calorie spreadsheets or cluttered charts, FoodSet focuses on what actually helps you stay consistent:
- Knowing your daily **target**
- Knowing **what to eat next**
- Getting **timely meal reminders**
- Syncing your routine across **Web** and **Android** (or using it **100% offline as a Guest**)

---

## 🔗 Official Links (v1.1.0)

| Resource | Link |
| :--- | :--- |
| 🌐 **Live Website** | [https://foodset.teamcargo.me](https://foodset.teamcargo.me/) |
| 📲 **Android App (Latest APK)** | [Download FoodSet.apk](https://github.com/MSMAXPRO/FoodSet-Releases/releases/latest/download/FoodSet.apk) |
| 📖 **About FoodSet** | [https://foodset.teamcargo.me/about](https://foodset.teamcargo.me/about) |
| ❓ **Help & FAQ** | [https://foodset.teamcargo.me/help](https://foodset.teamcargo.me/help) |
| ✉️ **Contact & Feedback** | [https://foodset.teamcargo.me/contact](https://foodset.teamcargo.me/contact) |
| 🔒 **Privacy Policy** | [https://foodset.teamcargo.me/privacy](https://foodset.teamcargo.me/privacy) |
| 📄 **Terms & Conditions** | [https://foodset.teamcargo.me/terms](https://foodset.teamcargo.me/terms) |

---

## 🧭 User Guide — How It Works

### 1. Intro & Sign-In
- **4-Step Intro (`01 / 04` – `04 / 04`)**: On your first visit, a clean walkthrough introduces Fitness Goals, Smart Home, Meal Schedule, and Cloud/Offline Sync. Returning users skip straight to Sign-In or their Dashboard.
- **Choose How to Start**:
  - **Continue as Guest**: Works immediately in your browser with local-first offline storage—no account required.
  - **Sign In / Sign Up**: Use **Email & Password** or **Google Sign-In** to save your profile in the cloud and sync between FoodSet Web and Android.

### 2. 11-Step Personalized Setup
FoodSet tailors your daily plan using a quick 11-step setup:
1. **Name**
2. **Main Goal** (Weight Loss, Weight Gain, Muscle Build, Maintain Weight)
3. **Preferred Pace**
4. **Gender**
5. **Age**
6. **Height & Weight** (with goal-based target weight validation)
7. **Activity Level**
8. **Dietary Preference** (`Vegetarian`, `Non-Vegetarian`, `Vegan`, `Eggetarian`)
9. **Meals Per Day**
10. **Cooking Style**
11. **Budget Preference**

After setup, you get a **Personalized Result Summary** with your daily calorie target (`kcal`), macro breakdown (`Protein / Carbs / Fat`), and BMI.

### 3. Using the Dashboard
- **🏠 Home**: Shows **Your Target**, a **Daily Health Tip**, and **Today's Meals** (Breakfast, Mid-Morning, Lunch, Evening Snack, Dinner). You can **Swap** any dish in one tap, edit meal times, and enable browser **Meal Notifications**.
- **🍽️ Meals**: Browse the full meal catalog with diet filters (`All`, `Vegetarian`, `Non-Vegetarian`, `Vegan`, `Eggetarian`) and toggle reminders per meal category.
- **⚙️ Settings**: Switch between **English** and **हिन्दी (Hindi)** anytime, and manage the master **Notifications** toggle.
- **👤 Profile**: View all 11 preferences, see your account email, **Save & Sync Account** (for Guest users—with an option to Keep or Replace data), **Update Profile & Goal**, **Log Out**, or **Delete Account**.

### 4. Themes & Responsive Layout
- **🌓 Light & Dark Mode**: Toggle anytime from the sidebar (desktop) or top bar (mobile).
- **💻 Desktop & 📱 Mobile**: Collapsible glassmorphism left sidebar on desktop and a clean compact header with a hamburger menu on mobile (`< 820px`).

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, CSS3 (Custom Properties, Light/Dark Themes) |
| **Auth & Cloud Sync** | Firebase Authentication (Email/Password & Google) & Cloud Firestore |
| **Local Persistence** | Browser `localStorage` (Guest & theme state) |
| **Notifications** | Browser `Notification` API |
| **Contact Form** | `sendmail.teamcargo.me` with topic selection, star rating & honeypot |
| **Hosting** | Vercel (with SPA rewrites & security headers) |

---

## 📁 Project Structure

```text
FoodSet Website/
├── public/                 # Static assets (app icon, etc.)
├── src/
│   ├── components/
│   │   ├── IntroSlides.jsx # 4-step intro, auth screen & session handling
│   │   └── WebAppFlow.jsx  # 11-step setup, Home, Meals, Settings & Profile
│   ├── pages/
│   │   ├── AboutPage.jsx   # About FoodSet
│   │   ├── HelpPage.jsx    # Help & FAQ
│   │   ├── ContactPage.jsx # Contact, feedback, bug report & rating form
│   │   ├── PrivacyPage.jsx # Privacy Policy
│   │   └── TermsPage.jsx   # Terms & Conditions
│   ├── App.jsx             # Router, sidebar/mobile nav, theme toggle & ErrorBoundary
│   ├── firebase.js         # Firebase App, Auth & Firestore setup
│   ├── index.css           # Light/Dark theme tokens & responsive styles
│   └── main.jsx            # React entry point
├── index.html              # SEO, Open Graph, Twitter Card & JSON-LD schema
├── package.json            # Dependencies & scripts
├── vercel.json             # Vercel SPA rewrites & security/APK headers
└── vite.config.js          # Vite configuration
```

---

## 💻 Local Development

```powershell
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev

# 3. Build for production
npm run build

# 4. Preview the production build
npm run preview
```

---

<div align="center">

**FoodSet • v1.1.0** • Made for everyday fitness nutrition • [foodset.teamcargo.me](https://foodset.teamcargo.me/)

</div>
