# Documentation technique

État au 27 novembre 2026 — restauration 1.0.1 (numéro proposé).

## Architecture et responsabilités

Site statique monopage, sans étape de compilation démontrée. `index.html` contient le contenu et les ancres, `css/style.css` les styles, `js/main.js` les interactions, `images/profile.jpg` la photographie. Les chemins relatifs doivent conserver ces dossiers. Police Inter et Font Awesome 6.4.0 chargées depuis des services externes : une connexion réseau peut être nécessaire pour ces ressources.

Dossier local constaté : `C:\Users\HP\Desktop\Portfolio\portfolio`. Éviter de mélanger ce dépôt avec RAPPORT_PHOSPHATINE.

## Identité visuelle héritée

Palette documentée en mars : beige #F3EDE4, bleu nuit #0F1B2D, blanc #FFFFFF, gris #374151, or #C89B3C, bordures #E7DCCB. Cartes Bento Grid, coins arrondis, ombres légères, police Inter. La cohérence exacte de ces valeurs avec le CSS restauré reste à vérifier dans le fichier.

## Sections et maintenance

| Ancre documentée initialement | Rôle | Intervention habituelle |
|---|---|---|
| #home | Présentation | Titre, profil, proposition de valeur |
| #impact | Indicateurs | Chiffres justifiés et périmètre |
| #projects | Réalisations | Cas d'usage, preuves, liens |
| #experience | Parcours | Dates, missions, résultats |
| #skills | Compétences | Outils réellement maîtrisés |
| #certificates | CV et certificats | Liens, documents publics autorisés |
| #contact | Contact | Coordonnées et réseaux |

La page restaurée affiche « Ingénieur Statisticien Data Analyst ». Les ancres et sous-sections doivent être confirmées dans le HTML actuel avant refonte. Les modèles JavaScript de projet, expérience et compétence du README initial sont des schémas documentaires ; leur utilisation effective dans le code n'est pas établie.

## Interactions et recette

Fonctions annoncées dans la documentation initiale : smooth scroll, Intersection Observer/fade-in, hover, header dynamique, lien actif, retour en haut, compteurs, parallax, menu mobile. Ne pas les considérer comme testées à ce stade.

- [x] Comparaison des quatre fichiers principaux à Cloudflare avant commit : identiques.
- [x] Affichage de la page d'accueil de la copie de production avec photo et CSS locaux.
- [ ] Ouvrir le fichier principal restauré avec Live Server et vérifier la console (F12).
- [ ] Vérifier dans Network que les ressources locales répondent correctement et que les types sont appropriés.
- [ ] Tester toutes les ancres et le lien actif, le retour en haut, les animations et les compteurs.
- [ ] Tester le menu mobile, la navigation clavier, le focus et les contrastes.
- [ ] Tester mobile, tablette, desktop et au moins deux navigateurs.
- [ ] Vérifier chaque lien de projet, CV, certificat et contact, sans envoyer de message de test à un tiers sans autorisation.
- [ ] Vérifier les preuves des indicateurs et retirer les chiffres non justifiés.

## Évolutions envisagées (non validées)

Priorité : contenu professionnel à jour, projets démontrables, CV et liens, SEO, accessibilité. Ensuite seulement : formulaire, blog, anglais, mode sombre ou CMS selon le besoin réel. Ne pas présenter les options de mars comme des fonctions effectivement disponibles.

## Règle de maintenance documentaire

Mettre à jour la description courante lors de chaque modification, ajouter une entrée datée à HISTORIQUE.md, préciser fichiers, raison, commandes, tests, résultat, commit et état de publication. Ne jamais insérer de mots de passe, jetons, données internes d'employeur ou informations non autorisées dans ce dépôt public.
