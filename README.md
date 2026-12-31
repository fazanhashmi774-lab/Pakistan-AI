# Pakistan AI

Pakistan ka apna AI chat app — Roman Urdu aur English mein madad.

**Founder & Owner: Faizan Hashmi**

## Features
- ChatGPT-style chat with saved chats (sidebar, typing effect)
- Account (Firebase Authentication, Email/Password) — chats Firestore mein save, har device par milti hain
- Built-in tools baghair API key ke: CV/letter help, captions & hashtags, business names, hisaab kitab, basic tarjuma, Pakistan/Kashmir maloomat, nokri/taleem/karobar mashwara
- Voice input, dark mode, Roman Urdu/English toggle
- AI engine settings (apni API key lagao to asal AI jawab)
- Installable PWA (manifest + service worker + 192/512 icons), Android app ke liye tayyar

## Setup (alag khata — Pakistan Marketplace se bilkul alag)
1. GitHub repo: `fazanhashmi774-lab/Pakistan-AI` → GitHub Pages (main branch, root)
   Live URL: https://fazanhashmi774-lab.github.io/Pakistan-AI/
2. Firebase project: `pakistan-ai-faizan` (alag project)
   - Authentication → Email/Password enable
   - Firestore Database (asia-south1), rules `firestore.rules` wali publish karo
   - Web app register karke config `index.html` mein `FIREBASE_CONFIG` mein paste karo
3. Android APK: PWABuilder se TWA package banao
   - Package ID: `io.github.fazanhashmi774_lab.pakistanai`
   - Signing key mehfooz rakho, public repo mein kabhi mat daalo
   - `assetlinks.json` domain root `/.well-known/` par is app ki entry add karo (Marketplace wali entry ke saath, usay change kiye baghair) taake app seedha khule, Chrome bar na aaye
