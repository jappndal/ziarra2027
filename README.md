# J’Y SERAI ! — Ziarra annuelle 2027 · AK Campaign Public

Application web publique qui permet à chaque participant de créer, télécharger et partager son affiche « J’Y SERAI ! » pour la Ziarra annuelle 2027 du Daara Serigne Mor Diop Ndar.

**Adresse publique :** https://jappndal.github.io/ziarra2027/

Le participant :

1. importe sa photo ;
2. la place au doigt (glisser, pincer pour zoomer, bouton « Recentrer ») ;
3. saisit son prénom, son nom et sa localité ;
4. choisit son format : Story 9:16, Feed 4:5 ou Carré ;
5. télécharge son affiche en PNG ou JPEG HD, ou la partage directement (WhatsApp, etc.).

L'application ne demande ni inscription, ni compte, ni serveur.

## Confidentialité

- La photo et le nom du participant sont traités **uniquement dans son navigateur**. L'affiche est fabriquée localement, sur un `<canvas>`.
- L'application ne fait aucune requête réseau en dehors de ses propres fichiers statiques. La politique de sécurité de contenu (CSP) bloque toute connexion sortante : `connect-src 'none'`.
- Aucune photo et aucun nom n'est enregistré : ni cookie, ni stockage local, ni statistiques de visite.

## Fidélité au modèle officiel

`assets/js/engine.js` est une **copie verbatim** du moteur de composition d'AK Campaign Studio PRO, dans sa version stable `1797315949-2cd8`.

- L'en-tête de chaque segment indique les lignes d'origine et leur empreinte SHA-256.
- Logos, photographies institutionnelles, palette, typographies et textes de l'événement sont ceux du modèle validé. Ils ne sont pas modifiables dans l'interface publique.
- Les logos ont été recompressés **sans perte** : leurs pixels sont identiques aux originaux.

## Structure

```
index.html              page unique (métadonnées Open Graph, CSP)
manifest.webmanifest    installation sur l’écran d’accueil
.nojekyll               publication telle quelle par GitHub Pages
assets/css/app.css      interface mobile d’abord
assets/js/engine.js     moteur de composition (copie verbatim de la version PRO)
assets/js/app.js        interface publique : photo, gestes, formulaire, export, partage
assets/fonts/           Montserrat, Cinzel, Cairo, Reem Kufi (WOFF2, licence OFL)
assets/img/             logos officiels, photographies, icônes, image de partage
```

Le site n'a pas d'étape de compilation : les fichiers sont servis tels quels. Tous les chemins sont relatifs, ce qui permet de le servir sous `/ziarra2027/`.

## Publication sur GitHub Pages

1. Pousser le contenu de ce dossier à la racine de la branche `main` du dépôt public `jappndal/ziarra2027`.
2. Dans *Settings → Pages*, choisir *Source : Deploy from a branch*, puis *Branch : `main`* et le dossier */ (root)*.
3. Attendre que le déploiement se termine (une à deux minutes), puis ouvrir https://jappndal.github.io/ziarra2027/

GitHub Pages sert le site en HTTPS.

## Test en local

```
python3 -m http.server 8000
```

puis ouvrir http://127.0.0.1:8000/

## Crédits

- Modèle officiel Ziarra 2027 et conception : Al Khadimiyyah TV.
- Polices : SIL Open Font License, voir `assets/fonts/LICENSE-OFL.txt`.
- Les logos et les photographies institutionnelles appartiennent à leurs titulaires. Ils ne sont pas couverts par une licence libre.
