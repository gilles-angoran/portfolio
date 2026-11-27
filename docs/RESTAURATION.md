# Restaurer le projet après perte des fichiers locaux

## Méthode normale

Après synchronisation GitHub, cloner le dépôt dans VS Code (Ctrl+Shift+P > Git: Clone) ou via Git Bash :

```bash
git clone https://github.com/gilles-angoran/portfolio.git
cd portfolio
git status
git remote -v
```

Ouvrir avec VS Code et Live Server. Vérifier la structure et les liens.

## Méthode de secours si GitHub est en retard

Depuis le dossier cloné, sauvegarder les fichiers modifiés et vérifier le statut Git. Créer un dossier de récupération distinct ; ne pas écraser le projet actif.

```bash
mkdir -p ../recuperation-production/{css,js,images}
cd ../recuperation-production
curl -fsSL https://portfolioangoran.pages.dev/ -o index.html
curl -fsSL https://portfolioangoran.pages.dev/css/style.css -o css/style.css
curl -fsSL https://portfolioangoran.pages.dev/js/main.js -o js/main.js
curl -fsSL https://portfolioangoran.pages.dev/images/profile.jpg -o images/profile.jpg
```

Examiner les références HTML et CSS, les autres ressources éventuelles et les réponses HTTP : une page de secours HTML peut être renvoyée à la place d'un fichier manquant. Comparer les fichiers avant remplacement, tester en local, puis intégrer uniquement les fichiers validés. Cette méthode récupère les ressources publiques, pas nécessairement le code serveur, l'historique, les fichiers privés ou la configuration Cloudflare.

## Incidents connus

- HTML sans style et image cassée : vérifier les chemins et dossiers relatifs. Le dépôt initial avait ses fichiers à la racine ; la production attendait css/, js/, images/.
- `[200~` ou `~` ajoutés lors du collage : Ctrl+C, puis saisir la commande manuellement ou utiliser le collage du terminal.
- LF/CRLF : avertissement de conversion de fins de ligne ; examiner les différences Git plutôt que supposer une modification fonctionnelle.
- `ahead of origin/main` : commit local non synchronisé ; vérifier puis pousser normalement.

Sauvegarde du 27 novembre : `../sauvegarde_avant_restauration/` contient les anciens HTML, CSS et JS ; ce n'est pas une copie autonome complète. L'historique Git conserve aussi les anciens fichiers suivis.
