![RiyadaFit: AI fitness coaching app](banner.png)

# RiyadaFit: AI fitness coaching app 🏋️

> Mobile fitness platform with AI-generated training plans and an AI coach, built with Flutter and Supabase.
> Owned by [@FirasMzoughi](https://github.com/FirasMzoughi). I joined as a **collaborator** and worked mainly on the **backend, security and store compliance**.

> The source code is private. This page summarizes the app and my contributions.

## 📸 Screenshots

![Training screens: home dashboard, today's session, weekly plan and monthly calendar](docs/screenshots/screens-training.jpg)

![AI screens: plan builder, AI program generator, AI coach chat and coach memo](docs/screenshots/screens-ai.jpg)

![App screens: launch screen, profile settings and Pro subscription paywall](docs/screenshots/screens-app.jpg)

## 📱 The app

- Personalized AI training plans (Supabase Edge Functions) and starter programs for new users
- Multi-month periodized plans with automatic progression
- Workout runner: lift blocks, circuits, rest timer, PR tracking and volume
- AI coach chat with context-aware answers
- Progress dashboard: strength charts, heatmap, weekly streak
- English and Arabic, metric / imperial units, Google Sign-In, subscriptions

**Stack:** Flutter · Riverpod · GoRouter · Freezed · Supabase (Auth, PostgreSQL, Storage, Edge Functions) · GitHub Actions · Codemagic

## 🛠️ My contributions

**Database & security**
- Baseline schema and numbered migrations (turned loose SQL files into a clean migration history)
- Storage hardening for the avatars bucket (access rules, allowed file types incl. HEIC/HEIF)
- Profiles lockdown plan with sanity limits and validation rules
- Account deletion cleanup (user data removed correctly)

**Subscriptions & AI safety**
- Fixed purchase verification: an unverified iOS purchase can no longer grant Pro access
- AI hardening: usage caps and prompt rules on the AI features
- AI data consent screen (Apple App Store guideline 5.1.2) and in-app reporting of AI-generated content
- About & legal section, privacy policy aligned with the store listings

**Quality & delivery**
- CI with GitHub Actions; obfuscated release builds on Codemagic (with symbol files kept)
- 21 widget tests for the consent gate, report sheet and legal section
- Accurate iOS permission strings (Info.plist), Android / iOS quick fixes
- Review of the Arabic translations

Work delivered through pull requests (branch per feature, reviewed and merged).

## 👤 Author

**Adam Cherif**: Flutter developer ([GitHub](https://github.com/cherif-adam), [LinkedIn](https://www.linkedin.com/in/cherif-adem-a157702a1/))
