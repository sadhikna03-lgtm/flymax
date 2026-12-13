# FlyMax വെബ്സൈറ്റ് — GitHub + Firebase സജ്ജീകരണം

ഈ ഫോൾഡറിലെ ഫയലുകൾ:

| ഫയൽ | എന്താണ് |
|---|---|
| `index.html` | മുഴുവൻ വെബ്സൈറ്റും (ഹോം, സേവനങ്ങൾ, ട്രാക്കിംഗ്, സ്റ്റാഫ് പാനൽ) |
| `logo-mark.png` | FlyMax ലോഗോ |
| `firestore.rules` | ഡാറ്റാബേസിന്റെ സുരക്ഷാ നിയമങ്ങൾ (Firebase-ൽ പേസ്റ്റ് ചെയ്യാൻ) |
| `README.md` | ഈ നിർദ്ദേശങ്ങൾ |

ആകെ ഏകദേശം 30 മിനിറ്റ് മതി. ഒരു Google അക്കൗണ്ടും ഒരു GitHub അക്കൗണ്ടും വേണം.

---

## ഭാഗം 1: Firebase പ്രോജക്റ്റ്

1. **https://console.firebase.google.com** തുറന്ന് Google അക്കൗണ്ട് വെച്ച് ലോഗിൻ ചെയ്യുക.
2. **Create a project** (അല്ലെങ്കിൽ Add project) അമർത്തുക. പേര്: `flymax`. Google Analytics വേണ്ട (ഓഫ് ചെയ്യാം).
3. പ്രോജക്റ്റ് തുറന്നശേഷം, ഹോം പേജിലെ **`</>` (Web)** ഐക്കൺ അമർത്തുക.
   - App nickname: `flymax-website`. "Firebase Hosting" ടിക്ക് ചെയ്യേണ്ട.
   - **Register app** അമർത്തുക.
4. അപ്പോൾ `firebaseConfig` എന്ന ഒരു കോഡ് കാണിക്കും. അതിൽ `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId` എന്നിവ ഉണ്ടാകും. ഇവ കോപ്പി ചെയ്ത് വെക്കുക.

### ലോഗിൻ (Authentication) ഓൺ ചെയ്യുക

5. ഇടതുവശത്തെ മെനുവിൽ **Build → Authentication → Get started**.
6. **Sign-in method** ടാബിൽ **Email/Password** തിരഞ്ഞെടുത്ത് **Enable** ചെയ്ത് Save ചെയ്യുക.
7. **Users** ടാബിൽ **Add user** അമർത്തി നിങ്ങളുടെ ഇമെയിലും ഒരു ശക്തമായ പാസ്‌വേഡും നൽകുക. സ്റ്റാഫ് പാനലിൽ ലോഗിൻ ചെയ്യാൻ ഇതാണ് ഉപയോഗിക്കുക. ഓരോ സ്റ്റാഫിനും ഇങ്ങനെ ഓരോ യൂസർ ഉണ്ടാക്കാം.

### ഡാറ്റാബേസ് (Firestore) ഉണ്ടാക്കുക

8. ഇടതുവശത്ത് **Build → Firestore Database → Create database**.
   - Location: നിങ്ങളുടെ അടുത്തുള്ളത് (ഉദാ: `asia-south1` Mumbai, അല്ലെങ്കിൽ `me-central1`).
   - **Start in production mode** തിരഞ്ഞെടുക്കുക.
9. **Rules** ടാബ് തുറക്കുക. അവിടെയുള്ളതെല്ലാം മായ്ച്ച്, `firestore.rules` ഫയലിലെ മുഴുവൻ കോഡും പേസ്റ്റ് ചെയ്യുക.
10. അതിൽ `your-email@gmail.com` എന്നതിന് പകരം ഘട്ടം 7-ൽ ഉണ്ടാക്കിയ ഇമെയിൽ (ചെറിയ അക്ഷരങ്ങളിൽ) എഴുതുക. കൂടുതൽ സ്റ്റാഫ് ഉണ്ടെങ്കിൽ: `['owner@gmail.com', 'staff1@gmail.com']`.
11. **Publish** അമർത്തുക.

---

## ഭാഗം 2: `index.html`-ൽ നിങ്ങളുടെ വിവരങ്ങൾ ചേർക്കുക

`index.html` ഒരു ടെക്സ്റ്റ് എഡിറ്ററിൽ തുറക്കുക (Notepad, VS Code, അല്ലെങ്കിൽ GitHub-ൽ തന്നെ ✏️ Edit).

**A. Firebase വിവരങ്ങൾ** — `PASTE YOUR FIREBASE SETTINGS HERE` എന്ന് തിരയുക. ഘട്ടം 4-ൽ കിട്ടിയ വിലകൾ ഓരോന്നും ഉദ്ധരണികൾക്കുള്ളിൽ ഇടുക:

```js
const FIREBASE_CONFIG={
 apiKey:'AIzaSy...',
 authDomain:'flymax-xxxx.firebaseapp.com',
 projectId:'flymax-xxxx',
 storageBucket:'flymax-xxxx.appspot.com',
 messagingSenderId:'1234567890',
 appId:'1:1234567890:web:abc123'
};
```

ഈ വിവരങ്ങൾ രഹസ്യമല്ല, വെബ്സൈറ്റിൽ ഇടാം. സുരക്ഷ നൽകുന്നത് ഭാഗം 1-ലെ Rules ആണ്.

**B. ഷോപ്പ് വിവരങ്ങൾ** — `Shop details` എന്ന് തിരയുക:

```js
const SHOP={
 wa:'971501234567',            // WhatsApp നമ്പർ: രാജ്യ കോഡ് ആദ്യം, + ഇല്ലാതെ, അക്കങ്ങൾ മാത്രം
 phone:'+971 50 123 4567',
 email:'info@yourshop.com',
 address:'Shop 12, ..., Dubai',
 hours:'Sat – Thu, 9 am – 9 pm'
};
```

---

## ഭാഗം 3: GitHub Pages-ൽ വെബ്സൈറ്റ് ഇടുക

1. **https://github.com** -ൽ ലോഗിൻ ചെയ്യുക. മുകളിൽ വലതുവശത്തെ **+ → New repository**.
   - Repository name: `flymax-website`
   - **Public** തിരഞ്ഞെടുക്കുക (സൗജന്യ GitHub Pages-ന് ഇത് വേണം).
   - **Create repository**.
2. **uploading an existing file** ലിങ്ക് അമർത്തുക. `index.html`, `logo-mark.png` എന്നിവ വലിച്ചിടുക. (`firestore.rules`, `README.md` ഇട്ടാലും കുഴപ്പമില്ല.) താഴെ **Commit changes**.
3. റിപ്പോസിറ്ററിയിൽ **Settings → Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main**, ഫോൾഡർ **/ (root)** → **Save**.
4. 1–2 മിനിറ്റിനുള്ളിൽ സൈറ്റ് ഈ വിലാസത്തിൽ വരും:
   `https://നിങ്ങളുടെ-username.github.io/flymax-website/`

### Firebase-ന് ഈ വിലാസം അനുവദിക്കുക

5. Firebase console-ൽ **Authentication → Settings → Authorized domains → Add domain**.
   `നിങ്ങളുടെ-username.github.io` ചേർക്കുക. (ഇത് ചെയ്തില്ലെങ്കിൽ സ്റ്റാഫ് ലോഗിൻ പ്രവർത്തിക്കില്ല.)

---

## ഭാഗം 4: പരിശോധിക്കുക

1. സൈറ്റ് തുറക്കുക → മെനു (☰) → **Staff panel** → ഘട്ടം 7-ലെ ഇമെയിലും പാസ്‌വേഡും നൽകി ലോഗിൻ ചെയ്യുക.
2. ഒരു ടെസ്റ്റ് ഫയൽ ചേർക്കുക. ഒരു ട്രാക്കിംഗ് ID കിട്ടും (ഉദാ: `FM-7K2Q9X`).
3. മറ്റൊരു ഫോണിൽ (ലോഗിൻ ഇല്ലാതെ) **Track your document** തുറന്ന് ആ ID നൽകുക. നില കാണണം.
4. സ്റ്റാഫ് പാനലിൽ ലെവൽ മാറ്റുക → ട്രാക്കിംഗ് പേജ് വീണ്ടും പരിശോധിക്കുക.
5. എല്ലാം ശരിയാണെങ്കിൽ ടെസ്റ്റ് ഫയൽ ഡിലീറ്റ് ചെയ്യുക.

---

## സ്വന്തം ഡൊമെയ്ൻ (ഉദാ: flymax.ae) — ആവശ്യമെങ്കിൽ

1. ഡൊമെയ്ൻ വാങ്ങിയ സ്ഥലത്ത് (GoDaddy, Namecheap തുടങ്ങിയവ) DNS-ൽ GitHub പറയുന്ന റെക്കോർഡുകൾ ചേർക്കുക.
2. GitHub-ൽ **Settings → Pages → Custom domain**-ൽ ഡൊമെയ്ൻ എഴുതി Save ചെയ്യുക. **Enforce HTTPS** ടിക്ക് ചെയ്യുക.
3. Firebase **Authorized domains**-ൽ പുതിയ ഡൊമെയ്‌നും ചേർക്കുക.

---

## സുരക്ഷയും സ്വകാര്യതയും

- ഉപഭോക്താക്കൾക്ക് ട്രാക്കിംഗ് ID കൃത്യമായി അറിയാമെങ്കിൽ മാത്രമേ ആ ഫയൽ കാണാൻ പറ്റൂ. എല്ലാ ഫയലുകളുടെയും ലിസ്റ്റ് സ്റ്റാഫിന് മാത്രം.
- ട്രാക്കിംഗ് ID-കൾ ക്രമരഹിതമാണ് (6 അക്ഷരങ്ങൾ), ഊഹിക്കാൻ പ്രയാസമാണ്.
- എന്നാലും പാസ്‌പോർട്ട് നമ്പർ, ഫോൺ നമ്പർ പോലുള്ള സ്വകാര്യ വിവരങ്ങൾ സൈറ്റിൽ സൂക്ഷിക്കരുത്. പേരും സേവനവും നിലയും മാത്രം മതി.
- പുതിയ സ്റ്റാഫിനെ ചേർക്കാൻ: Authentication-ൽ യൂസർ ഉണ്ടാക്കുക **ഒപ്പം** Firestore Rules-ലെ ഇമെയിൽ ലിസ്റ്റിൽ ചേർത്ത് Publish ചെയ്യുക. ജോലി വിട്ടവരെ രണ്ടിടത്തുനിന്നും നീക്കുക.

## ചെലവ്

Firebase-ന്റെ സൗജന്യ **Spark** പ്ലാൻ ഒരു ചെറിയ ഷോപ്പിന് സാധാരണ മതിയാകും. GitHub Pages സൗജന്യമാണ്. സ്വന്തം ഡൊമെയ്‌നിന് മാത്രം വർഷത്തിൽ ചെറിയ തുക.

---

## സേവന പേജുകൾ (32 പേജുകൾ) — GitHub-ൽ ഇടാൻ

ഈ ഫോൾഡറിലെ **എല്ലാ ഫയലുകളും** GitHub റിപ്പോസിറ്ററിയുടെ ഏറ്റവും മുകളിൽ (root) ഇടുക:

1. റിപ്പോസിറ്ററി → **Add file → Upload files**.
2. ഫോൾഡറിനുള്ളിലെ എല്ലാ ഫയലുകളും ഒരുമിച്ച് തിരഞ്ഞെടുത്ത് (Ctrl + A) വലിച്ചിടുക. ഫോൾഡർ അല്ല, ഫയലുകൾ.
3. **Commit changes**. പഴയ `index.html` പുതിയതുകൊണ്ട് മാറ്റപ്പെടും — അത് ശരിയാണ്.

ഫയലുകൾ:
- `index.html` — ഹോം പേജ് (ഓരോ സേവനത്തിനും "Details" ലിങ്ക്, താഴെ എല്ലാ സേവന പേജുകളുടെയും ലിങ്കുകൾ)
- `*-qatar.html` — 32 സേവന പേജുകൾ
- `service.css` — സേവന പേജുകളുടെ ഡിസൈൻ
- `sitemap.xml`, `robots.txt` — Google-ന് എല്ലാ പേജുകളും കണ്ടെത്താൻ
- `logo-mark.png` — ലോഗോ
- `img/` ഫോൾഡർ — സേവനങ്ങളുടെ ചിത്രങ്ങൾ (ഈ ഫോൾഡറും അപ്‌ലോഡ് ചെയ്യണം)

### Google-ൽ വരാൻ (നിർദ്ദേശം)
1. **search.google.com/search-console** → `https://www.flymaxservices.com` ചേർക്കുക (DNS TXT വഴി സ്ഥിരീകരിക്കുക — GoDaddy-യിൽ ചേർക്കാം).
2. **Sitemaps** → `sitemap.xml` എന്ന് ടൈപ്പ് ചെയ്ത് **Submit**.
