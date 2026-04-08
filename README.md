# 🚀 Portfolio — Développeur Front-End

Un portfolio professionnel complet construit avec **HTML5**, **CSS3**, **Bootstrap 5** et **JavaScript Vanilla**.

---

## 📁 Structure du projet

```
portfolio_fin/
├── index.html          ← Page d'accueil (Hero, Compétences, Projets, Services, CTA)
├── about.html          ← À propos (Parcours, Valeurs, Timeline, Outils)
├── projects.html       ← Projets avec filtres par catégorie
├── services.html       ← Services détaillés + Processus de travail
├── contact.html        ← Formulaire de contact + FAQ
│
└── assets/
    ├── css/
    │   └── style.css   ← Design system complet + composants
    ├── js/
    │   └── main.js     ← Interactions, animations, filtres
    ├── images/
    │   ├── hero/       ← Image hero section
    │   ├── projects/   ← Captures d'écran des projets
    │   └── profile/    ← Photo de profil
    └── docs/
        └── cv.pdf      ← CV à télécharger
```

---

## 🎨 Palette de couleurs

| Rôle | Couleur | Hex |
|------|---------|-----|
| Primaire | Bleu indigo | `#6366f1` |
| Secondaire | Violet clair | `#818cf8` |
| Accent | Ambre | `#f59e0b` |
| Succès | Vert | `#10b981` |
| Fond | Blanc cassé | `#f8fafc` |
| Texte | Gris foncé | `#1e293b` |

---

## 🛠️ Technologies utilisées

- **HTML5** — Structure sémantique
- **CSS3** — Variables CSS, Flexbox, Grid, Animations
- **Bootstrap 5.3** — Grille responsive et composants
- **JavaScript (ES6+)** — Animations, filtres, formulaires
- **Bootstrap Icons** — Iconographie complète
- **Google Fonts** — Inter + Poppins

---

## ✨ Fonctionnalités

- ✅ Design responsive (mobile-first)
- ✅ Navbar sticky avec effet glassmorphism au scroll
- ✅ Hero avec effet typewriter et floating cards
- ✅ Compteurs animés (stats)
- ✅ Barres de compétences animées (Intersection Observer)
- ✅ Filtres de projets par catégorie
- ✅ Formulaire de contact avec feedback visuel
- ✅ Accordion FAQ (Bootstrap)
- ✅ Timeline de parcours
- ✅ Bouton retour en haut
- ✅ Animations "reveal on scroll"
- ✅ Section CTA gradient
- ✅ Footer complet avec liens et réseaux sociaux

---

## 🚀 Comment utiliser

### Ouverture locale
Ouvrez simplement `index.html` dans votre navigateur.

### Personnalisation rapide

1. **Votre nom** : Remplacez `Aassia` dans tous les fichiers HTML
2. **Email** : Remplacez `votre@email.com` par votre vraie adresse
3. **Téléphone** : Mettez à jour `+225 00 00 00 00`
4. **Photo** : Placez votre photo dans `assets/images/profile/` et remplacez la `div` `.hero-avatar-placeholder` par une balise `<img>`
5. **CV** : Placez votre CV PDF dans `assets/docs/cv.pdf`
6. **Projets** : Ajoutez vos vraies images dans `assets/images/projects/`
7. **Liens sociaux** : Remplacez les `href="#"` par vos liens GitHub, LinkedIn, WhatsApp

---

## 📝 Personnalisation avancée

### Changer les couleurs
Éditez les variables CSS dans `assets/css/style.css` :
```css
:root {
  --clr-primary: #6366f1;      /* Couleur principale */
  --clr-secondary: #f59e0b;    /* Couleur d'accent */
}
```

### Ajouter un projet
Dans `projects.html`, dupliquez un bloc `.project-item` et changez :
- `data-category` : `vitrine`, `landing`, `app`, ou `ui`
- L'icône et la couleur du placeholder
- Le titre, la description et les tags
- Les liens démo et GitHub

---

## 👩‍💻 Auteur

**Aassia** — Développeur Front-End  
📍 Abidjan, Côte d'Ivoire  
🎓 Formé chez GoMyCode

---

*© 2025 — Fait avec ❤️ et Bootstrap 5*
