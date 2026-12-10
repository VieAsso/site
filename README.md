# Site de Qova

Site vitrine de [qovapp.com](https://qovapp.com), publié par GitHub Pages depuis la branche `main` (pas de build :
du HTML et un fichier CSS).

| Fichier | Page |
|---|---|
| `index.html` | Accueil |
| `support/index.html` | Support (adresse de contact, questions fréquentes) |
| `confidentialite/index.html` | Politique de confidentialité (lien dans l'app et dans App Store Connect) |
| `mentions-legales/index.html` | Mentions légales |
| `404.html` | Page introuvable, et page de secours des liens d'invitation `/join/<code>` quand l'app n'est pas installée |
| `.well-known/apple-app-site-association` | Liens d'invitation `https://qovapp.com/join/<code>` ouverts directement dans l'app (universal links) |
| `assets/style.css` | Styles, couleurs de la marque |
| `CNAME` | Domaine `qovapp.com` (ne pas supprimer) |

Pour voir le site en local : `npx serve .` puis ouvrir l'adresse affichée.
