# Ghani University — Islamic & Modern Sciences

Submitted / Maintained by **Abdul Basit**

## Kya tabdeeli ki gayi hai?
- Purane GitHub account ke tamam references hata kar clean submission folder ready kiya gaya hai.
- Credits aur Footer **Abdul Basit** ke naam par update kar diye gaye hain.
- Broken Google Sign-In error fix kar diya gaya hai:
  - Ab **Email / Password Sign In & Registration** foran kaam karta hai.
  - **Google Sign-In** `js/firebase-config.js` ke zariye apki apni Firebase config se connect hota hai — koi purana blocked domain error nahi aata.
- Zero build step: ye files seedha **GitHub Pages** par upload kar ke live chalayi ja sakti hain.

## GitHub Pages par Apne Naam se Link Banane ka Tareeqa
1. Apne GitHub account par nayi public repository banayein: `ghani-university`
2. Is folder ki saari files (`index.html`, `css/`, `js/`, `database/`, `README.md`) upload kar ke commit karein.
3. Repository ke **Settings → Pages** mein jayein.
4. **Source** mein `Deploy from a branch` select karein, Branch `main` aur folder `/ (root)` choose kar ke **Save** karein.
5. 1–2 minute baad aapka naya link ready hoga:
   `https://<apka-github-username>.github.io/ghani-university/`

## Real Google Sign-In Enable Karne ka Tareeqa (Firebase)
1. [Firebase Console](https://console.firebase.google.com/) par jayein aur apna naya project banayein.
2. **Build → Authentication → Sign-in method → Google** ko Enable karein.
3. **Authentication → Settings → Authorized domains → Add domain** par apna GitHub Pages domain add karein:
   `<apka-github-username>.github.io` (sirf domain likhein, `https://` ya `/ghani-university/` nahi).
4. **Project Settings → Your apps → Web app** se `firebaseConfig` copy kar ke `js/firebase-config.js` mein paste karein aur GitHub par commit kar dein.
