# Mera Notepad — apna online notepad (PC + mobile sync)

Ye ek hi file (`index.html`) ka notepad hai, notepad.pw ki tarah. Muse se alag,
apni website ki tarah khulta hai. PC par likho, mobile par dekho — notes tumhari
apni **private GitHub repo** mein sync hote hain.

## Kaise kaam karta hai

- **Page** GitHub Pages par rehta hai (public repo, sirf `index.html`).
- **Notes** ek alag **private repo** ki `notes.json` file mein save hote hain.
- Page GitHub ke API se notes parhta/likhta hai. Us ke liye ek token chahiye jo
  tum har device (PC, mobile) par sirf ek dafa Settings mein dalo ge.
- **Token sirf usi browser mein rehta hai** (localStorage) aur sirf
  `api.github.com` ko bheja jata hai. Token kisi ko mat do.
- Token na dalo to notepad **local mode** mein chalta hai: notes sirf usi device
  par save honge, doosri device par nahi dikhenge.

## Setup (ek dafa)

### 1. Data repo banao (private)
GitHub par naya repo banao, naam maslan `mera-notepad-data`, aur **Private**
rakho. "Add a README file" par tick kar do taake repo khali na ho.
Notes isi repo mein `notes.json` ban kar save honge (pehli sync par khud ban jayegi).

### 2. Token banao
GitHub → Settings → Developer settings → **Fine-grained personal access tokens**
→ Generate new token:

- **Repository access:** Only select repositories → sirf `mera-notepad-data`
- **Permissions → Repository permissions → Contents:** **Read and write**
- Expiry apni marzi ki rakho (khatam ho jaye to naya bana kar Settings mein dal dena)

Token copy kar lo — GitHub wo sirf ek dafa dikhata hai.

### 3. Page wali repo banao (public) aur Pages on karo
- Ek aur repo banao, naam maslan `notepad`, **Public** rakho.
- Is `index.html` ko us repo mein upload karo.
- Repo → Settings → **Pages** → Source: *Deploy from a branch* → Branch: `main`,
  folder: `/ (root)` → Save.
- Thodi dair mein page is link par khulega:
  `https://<tumhara-username>.github.io/notepad/`

### 4. Har device par sync lagao
PC aur mobile dono par page kholo → **⚙ Settings**:

- GitHub username dalo
- Private data repo ka naam dalo (`mera-notepad-data`)
- Branch: `main`
- Token paste karo
- **Connection test karo** → theek aaye to **Save karo**

Bas. Ab jo note PC par likho ge wo mobile par dikhega, aur mobile wala PC par.
Page har 30 second mein khud taaza ho jata hai; jaldi ho to **↻ Taaza karo** dabao.

## Roz ka istemal

- **+ Naya note** se note banao, har note ka short code hota hai jaise `/x7k2p9`.
- Likhte hi khud save/sync ho jata hai, upar status dikhta hai
  ("Save ho gaya ✓", "Sync ho raha hai…", "Offline — local save hai").
- Search se note dhoondo, **Text copy karo**, **.txt download** bhi hai.
- 🌙 se dark/light mode badlo.
- Note delete karne se wo doosri device se bhi hat jata hai.

## Khayal rakhna

- **Token kabhi page wali public repo mein mat likho**, aur kisi ko mat bhejo.
  Jis ke paas token hoga, wo tumhare notes parh/badla sakta hai.
- Data repo **private** hi rakho — public hui to notes sab ko dikhenge.
- Agar PC aur mobile par ek hi note ek saath badlo, to jo tabdeeli sab se
  aakhir mein save hui, wohi rahegi (nayi wali jeet-ti hai).
- Internet na ho to notes local save rehte hain; internet aate hi sync ho jata hai.
- Sync band karna ho to Settings mein **"Sync band karo (token hatao)"** dabao —
  token us browser se hat jayega.
