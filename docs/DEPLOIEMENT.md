# Déploiement et maintenance

## Configuration observée

Site https://portfolioangoran.pages.dev/ ; projet Cloudflare Pages `portfolioangoran` ; branche de production `main`. Tableau de bord https://dash.cloudflare.com/ > Workers et Pages. Le panneau Build affiche « Référentiel Git / Connexion » sans nom de dépôt : l'intégration automatique n'est pas confirmée. Aucun secret n'était affiché dans les captures de production ; ne pas en déduire qu'aucune configuration externe n'existe.

## Synchroniser GitHub

Après tests, vérifier le diff et les fichiers publics, puis :

```bash
git status
git remote -v
git add README.md docs/
git diff --cached --stat
git commit -m "Documentation de la restauration du portfolio"
git push origin main
git status
```

Vérifier le commit sur GitHub. Un push peut déclencher un déploiement si une intégration existe : confirmer le mode de publication dans Cloudflare avant de pousser si cette conséquence doit être évitée. Ne jamais utiliser --force pour résoudre un rejet de push sans diagnostic.

## Publication sur Cloudflare — procédure à confirmer

Ne pas créer un autre projet : conserver `portfolioangoran` et son URL. Dans Cloudflare, vérifier les détails du dernier déploiement et le mode de source. Si l'interface permet le déploiement direct, préparer un dossier de livraison contenant uniquement `index.html`, `css/`, `js/`, `images/` et les autres ressources publiques nécessaires. Ne pas téléverser `.git`, la documentation interne, les sauvegardes ou des secrets. Utiliser « Créer un déploiement », confirmer l'environnement production et contrôler le résultat. Si un dépôt Git est réellement connecté, suivre plutôt son processus de build. Ne pas modifier la liaison à l'aveugle.

Le parcours exact n'a pas encore été testé ; les intitulés de l'interface peuvent varier. Tester si possible une version d'aperçu avant production. Après publication, vérifier URL, ressources, navigation, mobile, liens et console. Noter le commit et l'identifiant de déploiement. En cas de problème, examiner l'option de retour à un déploiement antérieur dans Cloudflare avant toute suppression.
