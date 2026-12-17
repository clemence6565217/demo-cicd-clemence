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

## TP 08

- Prédiction (étape 7) : le build va passer à >= 80 % d'instructions sur `Version` (ou échouer si une branche de `parse`/`compareTo` n'est pas couverte).

>[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.77, but expected minimum is 0.80

- Écart (étape 8) : La couverture d'instructions reste à 77 % au lieu de 80 % car `nextPatch()` est à 0 % et il reste des instructions/branches non couvertes dans le constructeur et `compareTo`.


> [ERROR] High: Comparison of String parameter using == or != in org.sebsy.cicd.Version.sameRaw(String, String) [org.sebsy.cicd.Version] At Version.java:[line 71] ES_COMPARING_PARAMETER_STRING_WITH_EQ

- Run en échec : https://github.com/clemence6565217/demo-cicd-clemence/actions/runs/50061120280/job/154331871131#step:4:112
- Diagnostic (étape 12) : SpotBugs reproche de comparer deux paramètres `String` par référence avec `==` au lieu d'utiliser `.equals(...)`.


