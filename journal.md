## TP 07

| Run | Heure | Durée | Lien du run |
| --- | --- | --- | --- |
| prévu | 11:30 | 40s | -|
| 1er run | 11:36| 25s| https://github.com/clemence6565217/demo-cicd-clemence/actions/runs/49520292924 |
| 2e run | 11:45| 19s| https://github.com/clemence6565217/demo-cicd-clemence/actions/runs/49520292924|

- 1er run : `maven cache is not found`
- 2e run : `Cache restored successfully`
- Le second run est plus rapide car les dépendances Maven sont restaurées depuis le cache au lieu d'être retéléchargées

### Étape 7
- Prédiction : seule la branche `build (25)` va compiler (JDK 21 ne sait pas cibler la release Java 25)

> [ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]

### Étape 10
- Prédiction : le job passera au vert (avertissement par défaut) et aucun artifact ne sera produit.

> Warning: No files were found with the provided path: dossier-inexistant/*.jar. No artifacts will be uploaded.


