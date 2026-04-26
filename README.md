# 🐷 PiggyBank PWA

A virtual piggy bank for Emma & Liam — works offline, installs on any phone.

## Files
- `index.html` — the entire app (one file!)
- `manifest.json` — makes it installable as an app
- `sw.js` — service worker for offline use

---

## 🚀 How to put it on your phone (free, 5 minutes)

### Option A — Netlify Drop (easiest, no account needed)
1. Go to **https://app.netlify.com/drop**
2. Drag the entire `piggybank-pwa` folder onto the page
3. Netlify gives you a URL like `https://random-name.netlify.app`
4. Open that URL on your phone in Safari (iPhone) or Chrome (Android)
5. **iPhone**: tap the Share button → "Add to Home Screen"
   **Android**: tap the ⋮ menu → "Add to Home Screen" (or an install banner appears automatically)
6. Done — it's on your home screen like a real app! ✅

### Option B — GitHub Pages (free, keeps your URL forever)
1. Create a free account at https://github.com
2. Create a new repository called `piggybank`
3. Upload all 4 files
4. Go to Settings → Pages → Source: main branch → Save
5. Your app is live at `https://yourusername.github.io/piggybank`

---

## ✏️ Customise kids' names
Open `index.html` in any text editor (Notepad, TextEdit, VS Code).
Find this section near the top of the `<script>` tag:

```js
kids: [
  { name:'Emma', icon:'👧', ...
  { name:'Liam', icon:'👦', ...
```

Change `Emma` and `Liam` to your kids' actual names. Save and re-upload.

---

## 📱 Features
- Two kids with separate balances
- Add & withdraw money with notes
- Saving goals with emoji icons & progress bars
- Chores with rewards (auto-credited to balance)
- Weekly chore reset
- Full transaction history
- Works **offline** — no internet needed after first load
- Data saved on the device (localStorage)
