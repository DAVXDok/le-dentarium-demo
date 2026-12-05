# Le Dentarium — Landing Page Demo

**BIO-DIGITAL Design System** pour un cabinet dentaire de nouvelle génération.

## 🎨 Design System

- **Palette** : Carbon Black (#101110), Acid Green (#C6F55A), Liquid Silver (#BFC4C0), Ivory (#F1EFE5)
- **Typographie** : Syne (display), Inter (body), JetBrains Mono (data)
- **Shapes** : Biomorphic borders (12px 4px 12px 4px)
- **Mode** : Dark/Light toggle avec persistence localStorage

## ✨ Fonctionnalités

✅ **Hero Section** avec dégradé bio-digital  
✅ **9 Services Dentaires** — Consultation, Détartrage, Soins conservateurs, etc.  
✅ **Espace Patient** — RDV en ligne, Dossier médical, Ordonnances  
✅ **Contact** — Adresse, horaires, téléphone  
✅ **Responsive** — Mobile, Tablet, Desktop  
✅ **Animations** — Fade-up au scroll via IntersectionObserver  
✅ **Thème clair/sombre** — Toggle persistent

## 🚀 Déploiement sur Vercel

### 1. Cloner le repo ou zipper ce dossier

```bash
git clone <ton-repo> le-dentarium-demo
cd le-dentarium-demo
```

### 2. Pousser vers GitHub

```bash
git init
git add .
git commit -m "Init: Le Dentarium landing page demo"
git remote add origin https://github.com/[ton-user]/le-dentarium-demo.git
git push -u origin main
```

### 3. Déployer sur Vercel

**Option A** — Via CLI :
```bash
npm i -g vercel
vercel
```

**Option B** — Via dashboard Vercel.com :
1. Va sur https://vercel.com/dashboard
2. Click "New Project"
3. Import GitHub repo
4. Deploy

## 📂 Structure

```
le-dentarium-demo/
├── index.html          # Landing page (tout intégré)
├── vercel.json         # Config Vercel
└── README.md           # Ce fichier
```

## 🎯 Application Complète

Cette démo est juste la **landing page publique**.  
L'application complète (PHP/MySQL) est disponible sur :
- **Local** : http://localhost/le-dentarium/public/
- **Déploiement** : Railway.app / Render.com

## 👨‍💻 Tech Stack

- **Frontend** : HTML5, CSS3, JavaScript (Vanilla)
- **Icons** : Bootstrap Icons
- **Fonts** : Google Fonts (Syne, Inter, JetBrains Mono)
- **Hosting** : Vercel

## 📄 Licence

© 2026 Le Dentarium — OKOU Paul David Sabin

---

**URL de la démo** : https://le-dentarium.vercel.app
