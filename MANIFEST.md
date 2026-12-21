# **📜 Document de manifeste pour le web portfolio de Mickael Gaillard**

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) &nbsp; · &nbsp; ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) &nbsp; · &nbsp; ![JavaScript](https://img.shields.io/badge/JavaScript-Vanille-F7DF1E?logo=javascript&logoColor=black) &nbsp; · &nbsp; ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CLI-06B6D4?logo=tailwindcss&logoColor=white) &nbsp; · &nbsp; ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) &nbsp; · &nbsp; ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white) &nbsp; · &nbsp; ![Schema.org](https://img.shields.io/badge/Schema.org-JSON--LD-0A66C2) &nbsp; · &nbsp; ![Lighthouse](https://img.shields.io/badge/Lighthouse-100%20%7C%2097%20%7C%2096%20%7C%20100-F44B21?logo=lighthouse&logoColor=white)

</dib>

Date : 2026-12-21
## 🔍 Objectif du projet
Ce portfolio a pour but de :  
✅ Présenter mon identité professionnelle, mes compétences et mes projets ;  
✅ Offrir un accès structuré et ergonomique à mes contenus ;  
✅ Démontrer une maîtrise technique par le respect des normes (Performance, RGPD, A11y).
## 📁 Structure fonctionnelle
Rubrique | Description
---|---
Accueil | Introduction brève (« Comprendre d'abord. Décider ensuite. ») et deux appels à l'action : contact, réalisations
Présentation | Parcours, compétences
Qui suis-je ? | Parcours et formations & accès au CV en PDF
Compétences | Six cartes : Programmation, Bases de données, Machine learning, Analyse & visualisation, Gouvernance & RGPD, Outils & organisation
Réalisations | Moteur de recherche, filtres et cartes détaillées
Contact | Canaux directs et sécurisés
Menu <kbd>≡</kbd> | Switch mode clair/sombre, politique de confidentialité, mentions légales
## 🛠 Technologies intégrées
Technologie | Rôle
---|---
HTML5/CSS3 | Structure et mise en forme (feuille d'impression dédiée)
JavaScript (Vanille) | Logique sans framework (Légèreté)
Tailwind CSS (CLI) | Architecture CSS utilitaire pré-compilée
Schema.org (JSON-LD, microdonnées) | Données structurées : Person, Skill, credentials, navigation
SEO | Open Graph, Twitter Card, URL canonique, `sitemap.xml`, `robots.txt`
Content Security Policy | Politique de contenu déclarée dans le document
Git & GitHub Pages | Versioning, déploiement
## ⚖️ Aspects légaux et conformité
Aspect | Détails
---|---
Politique de confidentialité | Stricte (Aucune collecte par le site)
Mentions légales | Conformité LCEN (éditeur, hébergeur GitHub Inc., propriété intellectuelle)
Cookies & tracking | Zéro cookie tiers, zéro traceur
Flux vers des tiers | Hébergement GitHub Pages : l'adresse IP du visiteur est traitée par l'hébergeur ; `preconnect`/`dns-prefetch` vers `github.com` et `raw.githubusercontent.com`
## 🧠 Aspects neuroscientifiques et UX
Principe UX/Neuro | Intégration
---|---
Charge cognitive minimale | Navigation simple (dock fixe), structure claire
Attention et mémorisation | Animations d'entrée (Focus-in) pour guider l'œil, `prefers-reduced-motion` respecté
Accessibilité cognitive | Contrastes visant WCAG AA (écarts signalés par Lighthouse, voir dette technique), polices lisibles, lien d'évitement
Feedback | États de survol, info-bulles du dock, transitions douces
## 🌱 Aspects environnementaux
Objectif | Action
---|---
Empreinte réduite | Code léger ; optimisation des images à poursuivre (gain estimé : 534 KiB)
Sobriété numérique | Code minifié, icônes et images en WebP, icônes inutilisées supprimées
Performance | Chargement critique optimisé : LCP 1,1 s (mobile) / 0,6 s (desktop), CLS 0 / 0,003
## 🧑‍💼 Aspects de management de projet
Dimension | Mise en œuvre
---|---
Gestion des versions | Git, commits conventionnels (`feat`, `fix`, `refactor`, `perf`, `docs`, `chore`)
Documentation | Manifeste technique et Readme
Maintenance | Code modulaire ; HTML minifié
Tests | Validation responsive multi-devices ; audits Lighthouse (voir ci-dessous)
## 📊 Mesures qualité
<details><summary>Audit Lighthouse 13.8.0 du 2026-12-21 (cliquer pour déplier)</summary>

Catégorie | Mobile | Desktop
---|:-:|:-:
Performance | 100 | 100
Accessibilité | 97 | 97
Bonnes pratiques | 96 | 96
SEO | 100 | 100
Navigation par agents IA | 1/2 | 1/2

Métrique | Mobile | Desktop
---|:-:|:-:
First Contentful Paint | 1,1 s | 0,3 s
Largest Contentful Paint | 1,1 s | 0,6 s
Total Blocking Time | 0 ms | 0 ms
Cumulative Layout Shift | 0 | 0,003
Speed Index | 1,2 s | 0,5 s

Conditions : Moto G Power émulé en Slow 4G (mobile), desktop émulé (throttling personnalisé), HeadlessChromium 159, chargement initial d'une seule page. Mesures de laboratoire : aucune donnée utilisateur réelle disponible.
</details><details><summary>Dette technique identifiée (cliquer pour déplier)</summary>

Point | Constat
---|---
Contraste | Ratio insuffisant sur certaines paires fond/texte
ARIA | Rôles utilisés sur des éléments non compatibles
Liens | Liens identiques avec une même finalité à harmoniser
Images | Dimensions `width`/`height` absentes ; livraison optimisable (534 KiB)
Cache | Durées de cache à allonger (615 KiB estimés) ; limité par GitHub Pages
Console | Erreurs navigateur journalisées
Animations | 13 éléments animés non composités (desktop) ; ressources bloquant le rendu (280 ms, mobile)
Arbre d'accessibilité | Signalé comme mal formé (audit agentique)
Sécurité HTTP | CSP jugée inefficace contre le XSS, HSTS, COOP, XFO et Trusted Types : en-têtes non maîtrisables sur GitHub Pages
</details>

## 🧩 Fichiers associés
Fichier | Description
---|---
README.md | Présentation générale du projet
MANIFEST.md | Présent document, manifeste complet
PRIVACY.md | Politique de confidentialité
LEGAL.md | Mentions légales
ACCESSIBILITY.md | Déclaration d'accessibilité
robots.txt, sitemap.xml | Indexation
tailwind.config.js | Configuration Tailwind CSS
CHANGELOG.md | Historique des évolutions
<!-- LICENSE.md | (Si applicable) licence du code -->
## 🕵️ Éthique et transparence
Engagement éthique | Application
---|---
Respect des données personnelles | Pas de tracking
Transparence | Code source ouvert (hors assets protégés)
Accessibilité universelle | Compatible desktop et mobile ; audit automatisé à compléter par des tests manuels
Inclusion | Design universel (Dark/Light mode, A11y)
## 💡 Résumé
Ce manifeste formalise l’ensemble des engagements techniques, légaux, éthiques, cognitifs et environnementaux liés à la création de ce portfolio. Il servira de référence interne pour garantir :  
✅ La cohérence du projet ;  
✅ Le respect des normes légales (RGPD, mentions légales, accessibilité) ;  
✅ L’alignement UX/UI et neuroscientifique ;  
✅ Une démarche responsable et transparente.