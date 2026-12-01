# Ghizlane Daif — Portfolio

Portfolio professionnel bilingue (FR/EN), construit avec React et Vite.

## Lancer le projet
Prérequis : Node.js 18+ et npm.

```bash
npm install
npm run dev
```
Ouvrir l'URL indiquée par Vite, généralement http://localhost:5173.

## Build
```bash
npm run build
npm run preview
```

## Structure
- `src/App.jsx` : composants et contenu bilingue
- `src/styles.css` : design premium responsive
- `public/` : fichiers statiques (CV PDF, favicon, captures)

## Avant publication
1. Vérifier toutes les dates et descriptions.
2. Remplacer `CV_DAIF_GHIZLANE_PFE_26-27.pdf` dans `public/` lorsque vous souhaitez publier une version plus récente du CV.
3. Ajouter uniquement des captures d'écran réelles et partageables des projets.
4. Ajouter les URLs GitHub / démos quand elles sont prêtes.
5. Vérifier les informations de contact.

## Déploiement Vercel
Importer le dépôt GitHub, choisir Vite, commande `npm run build`, dossier `dist`.

Les descriptions n'inventent pas de résultats chiffrés. Les niveaux « bases » sont indiqués pour AWS/Azure et VMware.


## Version améliorée — fiches projets et captures

- Cartes projets retravaillées avec interactions et effets visuels plus soignés.
- Fiche détaillée bilingue FR/EN pour chaque projet, avec présentation, points clés et stack.
- Galerie de trois emplacements par projet pour intégrer les captures d'écran réelles.
- Fermeture de la fiche avec Échap ou clic à l'extérieur.
- Guide des noms et emplacements des images : `GUIDE_CAPTURES_PROJETS.md`.

Pour ajouter une capture, placez-la dans le dossier du projet correspondant sous `public/images/projects/` et utilisez le nom exact indiqué dans le guide.
