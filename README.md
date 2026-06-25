# Portfolio — Cindy Ophelia Razafiarimanjato

Portfolio professionnel statique (HTML / CSS / JavaScript), responsive, optimisé SEO et performances. Conçu pour être partagé sur LinkedIn et présenté à des recruteurs.

> **Démo en ligne :** https://rrco4337.github.io/portfolio/ *(à activer — voir « Déploiement »)*

---

## ✨ Caractéristiques

- **100 % statique** — aucun build, aucune dépendance à installer.
- **Responsive** — mobile, tablette, ordinateur.
- **Sections** : Accueil, À propos, Compétences, Projets, Expériences, Formation, Contact.
- **SEO** : balises meta, Open Graph (LinkedIn), Twitter Card, données structurées JSON-LD.
- **Accessibilité** : navigation clavier, lien d'évitement, `prefers-reduced-motion`.
- **Performances** : police préchargée, images en `loading="lazy"`, CSS/JS légers.
- **Boutons réseaux** : LinkedIn, GitHub, email et autres réseaux.

---

## 📁 Structure du projet

```
portfolio/
├── index.html              # Page principale (tout le contenu)
├── css/
│   └── style.css           # Styles (variables CSS en haut du fichier)
├── js/
│   └── main.js             # Menu mobile, animations, année auto
├── assets/
│   ├── CV.pdf              # ← Dépose ton CV ici (pour le bouton « Télécharger »)
│   └── img/
│       ├── favicon.svg
│       ├── photo.jpg       # ← Ta photo de profil
│       ├── og-image.jpg    # ← Image de partage LinkedIn (1200×630 px)
│       └── projet-1.jpg …  # ← Captures d'écran de tes projets
├── .github/workflows/
│   └── deploy.yml          # Déploiement automatique GitHub Pages
├── .nojekyll               # Empêche Jekyll de filtrer les fichiers
└── README.md
```

---

## ✏️ Comment modifier le contenu

Tout le texte se trouve dans **`index.html`**. Les éléments à personnaliser sont marqués **`[À COMPLÉTER]`** ou entre crochets `[…]`.

1. **Infos personnelles** : remplace `Cindy Ophelia Razafiarimanjato`, `[Intitulé de poste]`, l'accroche du hero.
2. **Liens réseaux** : remplace partout `https://www.linkedin.com/in/ton-profil`, `https://github.com/ton-utilisateur` et `ton.email@example.com`.
   - 💡 Astuce : utilise « Rechercher/Remplacer » de ton éditeur pour les changer tous d'un coup.
3. **Photo** : ajoute `assets/img/photo.jpg`. Sans photo, un dégradé avec tes initiales s'affiche automatiquement.
4. **CV** : dépose `assets/CV.pdf` pour activer le bouton « Télécharger mon CV ».
5. **Projets** : duplique un bloc `<article class="project">…</article>` pour ajouter un projet. Ajoute la capture dans `assets/img/` (sinon un placeholder « Capture à venir » s'affiche).
6. **Couleurs / police** : modifiables en haut de `css/style.css` dans le bloc `:root` (variable `--color-accent`, etc.).
7. **SEO** : mets à jour le `<title>`, la `<meta name="description">`, les balises Open Graph et le bloc JSON-LD en haut de `index.html`.

### Formulaire de contact (optionnel)
Le formulaire utilise [Formspree](https://formspree.io) (gratuit) :
1. Crée un compte sur formspree.io et un nouveau formulaire.
2. Remplace `TON_ID` dans `index.html` (`action="https://formspree.io/f/TON_ID"`).

---

## 👀 Prévisualiser en local

Ouvre simplement `index.html` dans un navigateur, **ou** lance un petit serveur local :

```bash
# Avec Python (déjà installé sur macOS/Linux)
cd portfolio
python3 -m http.server 8000
# puis ouvre http://localhost:8000
```

---

## 🚀 Déploiement sur GitHub Pages

### Étape 1 — Créer le dépôt et pousser le code
```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
# Crée d'abord un dépôt nommé « portfolio » sur github.com, puis :
git remote add origin https://github.com/rrco4337/portfolio.git
git push -u origin main
```

### Étape 2 — Activer GitHub Pages
1. Sur GitHub, va dans **Settings → Pages**.
2. Dans **Build and deployment → Source**, choisis **GitHub Actions**.
   *(Le workflow `.github/workflows/deploy.yml` est déjà inclus et se lance à chaque `push`.)*
3. Attends ~1 minute : ton site sera en ligne sur
   **`https://rrco4337.github.io/portfolio/`**

> 💡 Pour une URL plus courte (`https://rrco4337.github.io/`), nomme le dépôt
> `rrco4337.github.io` au lieu de `portfolio`.

### Redéployer après une modification
```bash
git add .
git commit -m "Mise à jour du contenu"
git push
```
Le site se met à jour automatiquement en ~1 minute.

---

## 🔁 Alternatives de déploiement

- **Netlify** : glisse-dépose le dossier sur [app.netlify.com/drop](https://app.netlify.com/drop) — aucun compte requis pour tester.
- **Vercel** : `npx vercel` dans le dossier, puis suis les instructions.

---

## 📌 Checklist avant de partager sur LinkedIn

- [ ] Remplacé tous les `[À COMPLÉTER]` et liens `ton-profil` / `ton-utilisateur`.
- [ ] Ajouté photo, CV et captures de projets.
- [ ] Mis à jour le `<title>`, la description et l'image Open Graph (`og-image.jpg`, 1200×630).
- [ ] Vérifié l'aperçu du lien avec le [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/).
- [ ] Testé sur mobile et ordinateur.

---

© Cindy Ophelia Razafiarimanjato — Modèle de portfolio statique.
# portofolio
