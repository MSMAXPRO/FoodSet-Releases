# FoodSet

**FoodSet** is a personalized Android diet planner, calorie counter, and meal-tracking companion, accompanied by its official web portal at **[foodset.teamcargo.me](https://foodset.teamcargo.me)**.

## Download

- **Latest Android APK:** [Download FoodSet.apk](https://github.com/MSMAXPRO/FoodSet-Releases/releases/latest/download/FoodSet.apk)

## Key Features

- **16-Step Personalization:** Calculates BMR, TDEE, BMI, daily calorie & macro targets (Protein, Carbs, Fat), and daily hydration goals.
- **Allergy & Preference Filtering:** Strictly excludes selected allergies (Dairy, Peanuts, Tree Nuts, Eggs, Soy, Gluten, Fish, Shellfish) and disliked foods across 56+ Indian and global meals.
- **5 Connected Tabs:**
  - **Home:** Daily Calorie Arc, Net Calories, Up Next meal spotlight, hydration droplets, step tracking, and healthy habits.
  - **Meals:** 7-day schedule, serving scaler (`0.75x`–`1.5x`), smart meal swaps, favorites, and 56+ dish explorer.
  - **Plan:** Weekly nutrition roadmap, 7-day calorie balance chart, and searchable Weekly Grocery List.
  - **Progress:** Weight check-ins, goal ETA, 4-zone BMI scale, and 7-day adherence chart.
  - **Profile:** Editable metrics, Guest Mode (local-first), and optional Email / Google sign-in with Cloud Firestore sync.
- **Customization:** Light / Dark / System themes, 4 accent colors, unit switching (`kg`/`lb`, `cm`/`ft & in`, `kcal`/`kJ`, `ml`/`oz`), and English / Hindi support.

## Website Tech Stack (`website/`)

- **Framework:** React + Vite
- **Hosting:** Vercel (`vercel.json` SPA rewrites & security headers)

### Local Development

```bash
cd website
npm install
npm run dev
```

### Production Build

```bash
cd website
npm run build
```

## Support & Legal

- **Website:** [https://foodset.teamcargo.me](https://foodset.teamcargo.me)
- **Contact:** `msmaxpro@teamcargo.me`
- **Privacy Policy:** [foodset.teamcargo.me/privacy](https://foodset.teamcargo.me/privacy)
- **Terms & Conditions:** [foodset.teamcargo.me/terms](https://foodset.teamcargo.me/terms)

## License

This project is licensed under the [MIT License](LICENSE).
