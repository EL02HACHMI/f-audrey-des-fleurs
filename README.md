# F'Audrey Des Fleurs - maquette

Concept design de site vitrine pour une fleuriste indépendante à Amiens.

## Publication GitHub Pages

Le site est statique et se trouve dans `dist/`.

Après connexion à GitHub :

```powershell
gh auth login
gh repo create f-audrey-des-fleurs --public --source . --remote github --push
```

GitHub Actions déploiera automatiquement la maquette avec le workflow `.github/workflows/github-pages.yml`.

L'URL finale sera visible dans l'onglet `Actions` ou `Settings > Pages` du dépôt GitHub.
