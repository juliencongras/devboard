Q1. Dans l'onglet Actions, comment les jobs api et front sont-ils disposés sur le graphe de l'exécution ? Pourquoi ?
Ils s'exécutent en parallèle avant e2e.
Car il ne sert à rien de lancer e2e si api ou front ont un problème.

Q2. Relevez la couverture globale des lignes et celle des branches. Pourquoi celle des branches est-elle nettement plus basse ?

Q3. Dans le rapport HTML, trouvez la ligne rouge de app.js. Quel cas n'est jamais testé ? Quel test faudrait-il écrire ?

Q4. Quel message avez-vous obtenu avec le seuil à 75 ? Quel code de sortie ? Que se passera-t-il dans le pipeline si la couverture passe sous un seuil ?
ERROR: Coverage for branches (69.56%) does not meet global threshold (75%)
Code de sortie 1.

Q5. Pourquoi l'étape de publication porte-t-elle if: always() ? À quoi sert retention-days: 7 ?
Pour être sûr qu'elle s'exécute même si les étapes précédentes ratent.
retention-days: 7 est une limite en jours que l'on fixe.
Au bout des 7 jours, l'artefact généré est supprimé des serveurs github et n'est plus téléchargeable.

Q6. Décrivez en une phrase ce que vérifie chacun des deux scénarios. Pourquoi le titre de la tâche créée contient-il Date.now() ?
Le 1er scénario sur '/' vérifie qu'un h1 DevBoard existe et que la version ne doit pas contenir de texte et qu'elle doit être renseignée.
Le 2eme scénario sur '/' ajoute une tache, vérifie qu'elle existe, qu'elle puisse re checkable, et qu'elle puisse être supprimée.
Pour récupérer le timestamp du moment et qu'il soit unique. Cela évite de vérifier une autre tache que celle que l'on a créé.

Q7. Pourquoi le job e2e dépend-il des jobs api et front ? Que se passerait-il, en temps et en minutes de calcul, sans ce needs ?
Au cas où il y ait une erreur sur le code au niveau de api et front. Cela ne servirait à rien de faire des tests end to end.
Techniquement plus rapide s'il n'y a pas d'erreurs vu que les trois jobs se lanceraient en même temps. Mais s'il y a des erreurs, plus lent vu qu'e2e se lance dans tous les cas.

Q8. Lors de l'échec, quelles étapes du job e2e se sont exécutées après « Lancer Cypress » ? Expliquez pourquoi chacune s'est exécutée ou non.
Elles se sont toutes lancées.
Afficher les logs des conteneurs, Publier les captures d'écran : if: failure() veut dire que ces étapes se lancent SI il y a une erreur.
Arrêter la stack : Se lance tout le temps grâce à if: always().
Post Récupérer le code : On peut récupérer le code même si Cypress a un problème.
Complete job : Le travail est terminé dans tous les cas.

Q9. Pourquoi règle-t-on le nombre d'approbations requises à 0, alors qu'en entreprise on en exige au moins une ?
Car la personne qui a demandé la pull request ne compte pas pour les approbations et que l'on est seul sur ce repo.

Q10. Après avoir créé la règle, vous renommez le job « API - lint et tests » en « API ». Que devient votre prochaine pull request ? Comment corriger ?
Elle est en conflit avec les règles pulls requests du repository.
Soit on change le nom sur ce qui ils étaient avant, soit on change leurs noms dans les règles du repo.

Q11. Pour quelles pannes le symptôme apparaissait-il loin de sa cause ? Comment avez-vous remonté jusqu'à elle ?
C'est généralement le cas lorsqu'une panne affecte e2e mais vient de api ou de front.
J'ai simplement lu les logs d'erreurs.

Q12. La panne 3 ne casse aucun test, et pourtant le pipeline est rouge. Pourquoi est-ce une bonne chose ?
Cela veut dire que nos tests peuvent détecter des erreurs même si le code est techniquement bon et ne casse rien.

#
Modification à faire
Votre prédiction
Ce qui s'est passé
2
Dans api/src/app.js, remplacer res.status(201) par res.status(200)
Le job api sera rouge. A l’étape lint. Une erreur de status.
Le job api est rouge. A l’étape Tests et couverture.
AssertionError: expected 200 to be 201 // Object.is equality
3
Dans api/tests/tasks.test.js, supprimer les tests « refuse une tâche sans titre » et « renvoie 404 pour une tâche inconnue »
Tout les jobs seront verts avec aucune erreurs.
Le job api est rouge. A l’étape Tests et couverture.
Error: Process completed with exit code 1.
4
Dans ci.yml, décaler une ligne run: de deux espaces vers la gauche
Soit le workflow ne commence pas vu qu’il y a une erreur au niveau de la composition. Soit e2e vu que c’est là que j’ai décaler le run. Si c’est ce dernier, je ne pense pas que le job va se lancer.
Le workflow ne commence pas.
Invalid workflow file: .github/workflows/ci.yml#L96
You have an error in your yaml syntax on line 96

5
Ajouter "dayjs": "^1.11.0" dans les dependencies de api/package.json, sans lancer npm install
Le job api sera rouge. Erreur à installer les dépendances.
Message d’erreur au niveau d’une dépendance non trouvée.
Le job api est rouge.
Erreur à installer les dépendances.
Error: Process completed with exit code 1.
7
Dans front/nginx.conf, remplacer api:3000 par api:3001
Le job front sera rouge. Erreur à Lint.
Message d’érreur au niveau des port.
Le job e2e est rouge.
Erreur à lancer cypress.
AssertionError: Timed out retrying after 4000ms: Expected to find content: 'Tâche E2E 1796741840115' within the selector: '[data-cy="task"]' but never did.
8
Dans docker-compose.yml, remplacer 127.0.0.1 par localhost dans le healthcheck de l'API
Le job front sera rouge.
Erreur à Lint.
Message d’érreur au niveau de l’adresse.
Le job e2e est rouge.
Erreur à lancer la stack complète.
Error: Process completed with exit code 1.
