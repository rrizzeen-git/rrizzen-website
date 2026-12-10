# rrizzen.com

Site vitrine de RRIZZEN (agence de marketing digital, Tanger). Une seule page statique : `index.html` + images, hébergée sur Vercel.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | La page (HTML, CSS et JS dans un seul fichier) |
| `logo.png`, `favicon.png`, `favicon.ico` | Logo et icônes |
| `og-image.jpg` | Image d'aperçu quand on partage le lien (WhatsApp, Facebook, LinkedIn), 1200 × 630 |
| `robots.txt`, `sitemap.xml` | Pour Google (Search Console) |

## Déployer

- **Si Vercel est connecté à ce dépôt** : chaque commit sur `main` est mis en ligne automatiquement ; chaque Pull Request reçoit un lien de prévisualisation.
- **Sinon** : Vercel → le projet du site → Settings → Git → Connect Git Repository → `rrizzeen-git/rrizzen-website`, branche `main`, sans commande de build, dossier racine `./`.

## Vérifier après chaque mise en ligne

- https://rrizzen.com/og-image.jpg affiche l'image
- https://rrizzen.com/robots.txt et https://rrizzen.com/sitemap.xml s'ouvrent
- Le lien partagé dans WhatsApp montre l'aperçu (ajouter `?v=2` pour contourner le cache)
