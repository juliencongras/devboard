Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?
Les trois dossiers/fichier principaux sont :
Le dossier src qui contient les fichiers qui vont permettre de construire l'application (La logique et les routes utilisées, tout ce qui va être en rapport avec l'application en elle-même).
Le fichier docker-compose.yml, qui va donner à Docker les renseignements dont il a besoin pour construire un 'compose' de l'application.
Et les fichiers test.js dans les dossiers tests, qui vont permettre d'effectuer des tests automatisés.

Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?
Pour /api/tasks, nginx transmet la requête à "api", qui est le nom du service dans docker-compose.yml. Pour api/health, healthcheck de api serait lancé.
Pour /, nginx transmet la requête à /index.html.

Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?
L'état healthy signifie qu'aucun problème n'est survenu lors du healthcheck.
test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]

Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?
Pour être sûr que l'application n'a aucun problème et ne pas afficher d'erreurs.

Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?
Car -v enlève également le volume qui contient les tâches.

Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?
La première étape sert à définir l'image de base tout en la liant à build. Le AS est l'équivalent de faire un let build = node:26-alpine. WORKDIR crée le répertoire app et le définit comme la cible des instructions qui suivent.
COPY package*.json copie tous les fichiers package, peu importe ce qui suit, qui se finissent en .json dans /app.
L'image finale contient nginx:stable-alpine et /app.

Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?
Pour éviter de faire des erreurs et de modifier le code par inadvertance alors que l'on veut juste changer la version.

Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?
npm install met à jour les dépendances alors que npm ci installe une copie exacte. npm ci convient mieux pour éviter d'avoir des problèmes de compatibilité entre plusieurs versions.

Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?
J'ai obtenu le code 1. Un outil de CI s'en sert en récupérant cette valeur et en voyant si les tests se sont bien passés.

Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.
Les tests de l'API sont les suivants :
 ✓ tests/tasks.test.js (7 tests) 129ms
   ✓ GET /api/health (1)
     ✓ répond ok avec la version 54ms
   ✓ API des tâches (6)
     ✓ renvoie une liste vide au départ 8ms
     ✓ crée une tâche 20ms
     ✓ refuse une tâche sans titre 5ms
     ✓ marque une tâche comme faite 16ms
     ✓ supprime une tâche 15ms
     ✓ renvoie 404 pour une tâche inconnue 6ms
Il s'agit de tests d'intégrations, vu qu'ils testent l'intégralité de l'API des tâches.

Les tests du front sont :
 ✓ tests/unit/TaskItem.test.js (4 tests) 72ms
   ✓ TaskItem (4)
     ✓ affiche le titre de la tâche 45ms
     ✓ barre la tâche quand elle est faite 9ms
     ✓ émet "toggle" quand on coche la case 9ms
     ✓ émet "remove" quand on clique sur supprimer 6ms
Il s'agit de tests unitaires, vu qu'il s'agit de tests isolés qui ne testent que TaskItem.

Q11. Citez deux avantages de la pull request par rapport à un push direct sur main, même pour un développeur seul.
Cela permet d'éviter de faire des erreurs dans le main et de les faire plutôt sur une branche à part avant de merger avec main.
Cela nous permet aussi de lancer des tests quand on fait une pull request pour vérifier qu'il n'y aura pas de souci entre le contenu de la branche main et de l'autre branche.

Q12. Pourquoi le workflow commence-t-il par actions/checkout ?
Car la vm de github est vide et ne contient pas nos fichiers. Elle doit donc les récupérer.

Q13. Quand le lint a échoué, l'étape « Tests » s'est-elle exécutée ? Pourquoi ?
L'étape "Tests" ne s'est pas exécutée.
Dans un job (dans ce cas, api), les steps se lancent l'un après l'autre. Si un échoue, les suivants ne se lancent pas.

Q14. Décrivez, en 4 étapes, votre démarche face à un pipeline rouge.
1. Aller voir le log de l'échec dans la pipeline.
2. Repérer les erreurs et où elles se trouvent dans le code.
3. Corriger les erreurs.
4. Relancer la pipeline avec le code corrigé.