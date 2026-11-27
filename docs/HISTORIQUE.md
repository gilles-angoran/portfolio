# Historique du portfolio

## 17 mars 2026 — Version 1.0.0 (date inscrite au README initial)

Documentation initiale : site monopage, design Bento Grid, sections et interactions annoncées. Les étapes exactes de développement initial ne sont pas disponibles dans les éléments consultés. Ne pas les reconstituer comme des faits.

## Avant le 27 novembre 2026 — Divergence GitHub / Cloudflare

Le dépôt contenait cinq fichiers à la racine, deux commits visibles, dernier commit initial affiché `9ce6518`. Cloudflare montrait une production réussie datant d'environ sept mois, branche main, projet portfolioangoran. Le HTML public contenait des modifications absentes du dépôt. La cause historique précise et la méthode du premier déploiement ne sont pas confirmées.

## 27 novembre 2026 — Restauration

1. Identification du projet Cloudflare et du dépôt gilles-angoran/portfolio.
2. Clonage par VS Code dans Desktop/Portfolio/portfolio.
3. Premier test local : HTML brut, CSS et photo absents. Diagnostic avec `grep -nE 'stylesheet|<script|<img' index.html` : les chemins attendus n'existaient pas.
4. Création des dossiers css, js, images et déplacements avec git mv. Affichage visuel rétabli.
5. Téléchargement de la page publique avec `curl -fL https://portfolioangoran.pages.dev/ -o index_production.html` (42 Ko observés). Comparaison HTML : 45 insertions, 47 suppressions.
6. Diagnostic des chemins de production : css/style.css, js/main.js, images/profile.jpg, plus CDN externes. Une erreur de collage `[200~`/`~` a empêché une commande de s'exécuter ; commande relancée correctement.
7. Téléchargement séparé des trois ressources. Comparaison binaire : CSS et JS différents, photo identique. Les fins de ligne Windows pouvaient expliquer certaines différences.
8. Sauvegarde des anciens HTML, CSS, JS dans `../sauvegarde_avant_restauration/`, puis remplacement par les fichiers de production ; suppression de la copie redondante de la photo.
9. Vérification des quatre ressources contre les URL de production par curl et cmp : toutes identiques avant commit.
10. Commit local `79d79ce` : « Restauration du portfolio depuis Cloudflare Pages - 27 novembre 2026 ». Git indique 4 fichiers changés, 90 insertions, 47 suppressions ; CSS déplacé (96 % de similarité), photo et JS déplacés (100 %). Le JS est donc identique selon la comparaison Git malgré la différence binaire initiale. Arbre de travail propre, branche locale en avance d'un commit sur origin/main.
11. Documentation initiale intégrale communiquée par le propriétaire. Nouvelle organisation proposée, à installer et à committer.

## À suivre

Validation fonctionnelle, commit de documentation, push GitHub, vérification de l'état Cloudflare, puis refonte. Aucun push ni nouveau déploiement n'a été confirmé à ce stade.

## 27 novembre 2026 - Integration GitHub et Cloudflare

- Depot connecte : gilles-angoran/portfolio.
- Branche de production : main.
- Deploiements automatiques actives.
- Commande de build : `mkdir -p dist && cp -r index.html css js images dist/`.
- Repertoire de sortie : dist.
- Premier deploiement automatique : reussi (commit 5b1d3a9).

## 27 novembre 2026 - Nettoyage Cloudflare

- Deploiement automatique valide.
- Projet redondant angoranportfolio supprime.
- Projet officiel conserve : portfolioangoran.
- Adresse officielle : https://portfolioangoran.pages.dev/
