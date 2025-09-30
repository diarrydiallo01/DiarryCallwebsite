
# DiarryCall — One-page site (React + Vite + Tailwind)

Bilingue FR/EN avec sections Services, Offres, Atouts, Fondatrice et Contact. Les logos et le kit PPTX sont inclus dans `public/assets/`.

## Déploiement rapide

### Netlify
1. Créez un nouveau site depuis **New site from Git** ou **Deploy manually**.
2. Si via Git : poussez ce dossier dans un repo, connectez-le à Netlify.
3. **Build command**: `npm run build`  
   **Publish directory**: `dist`
4. Ajoutez ce fichier à la racine (déjà présent) : `netlify.toml`.

### Vercel
1. Importez le repo dans Vercel.
2. **Framework Preset**: *Vite* (ou *Other* si non détecté)
3. **Build Command**: `vite build` (ou `npm run build`)  
   **Output**: `dist`
4. `vercel.json` est déjà inclus.

## Local
```bash
npm install
npm run dev
# build
npm run build
npm run preview
```

## Assets
- `public/assets/DiarryCall_Logo_1_Transparent.png`
- `public/assets/DiarryCall_Logo_2_BlackWhite.png`
- `public/assets/DiarryCall_Kit_Prospection_Final.pptx`

Le bouton "Télécharger le kit" pointe vers ce PPTX.
