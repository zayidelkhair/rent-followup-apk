# Rent Follow-Up AI — Android APK (v1.0.2)

Direct download for testing on Android (minSdk 26 / Android 8.0+):

- **Latest Release APK:** https://github.com/zayidelkhair/rent-followup-apk/releases/latest/download/RentFollowUpAI.apk
- **Raw APK File:** https://github.com/zayidelkhair/rent-followup-apk/raw/main/RentFollowUpAI.apk
- **Backend Web App:** https://rent-followup-ai.vercel.app

## What's New in v1.0.2
- **Android 15+ Edge-to-Edge Safe Layout:** Applied native `WindowInsets` (`systemBars`, `displayCutout`, and `ime`) padding + `adjustResize` so the bottom content, cards, and modal buttons never fall behind the Android Back/Home/Recents bar or keyboard.
- **Unified Focus Queue (`🎯 المطلوب`) & Zero Vertical Bloat:** Replaced duplicate KPI/tab bars with a single compact mental model (`🎯 للمتابعة` combining overdue + today + upcoming `0/1/3/5/7` days, plus 1-tap `🔴 متأخر / 🟠 اليوم / 🟡 قادم` sub-chips and 1-tap `⬆️/⬇️` direction flip).
- **Pure Calendar & Reconciliation Logic:** Real calendar date differences, automatic escalation of expired promises, service room separation (`C-Kitchen`), and read-only auto-clear when a room becomes vacant or changes tenant.
