# Orar Hub (CTI 1109 · AIA 1102 · SSC-I Master)

Aplicație offline, un singur `www/index.html`.

## APK fără Android Studio (GitHub Actions)
1. Creează un repo nou pe GitHub și urcă TOT conținutul acestui folder (inclusiv `.github`).
2. Tab-ul **Actions** → workflow-ul **Build APK** pornește singur (sau „Run workflow").
3. După ~5 min, deschide rularea → **Artifacts** → `orar-apk` → descarcă `app-debug.apk`.
4. Pe telefon: permite „instalare din surse necunoscute" și instalează APK-ul.

## Alternativ
- Android Studio: `npm install && npx cap add android && npx cap sync && npx cap open android`
- PWA: pune folderul `www/` pe orice hosting HTTPS, apoi „Adaugă pe ecranul principal".
