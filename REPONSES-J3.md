Q1. Relevez les notes de fiabilité (Reliability), de sécurité (Security) et de maintenabilité (Maintainability) de DevBoard, ainsi que le verdict du quality gate.
Reliability : A, Security : C, Maintainability A. Quality gate : Sonar way Not computed.

Q2. Qu'a répondu docker compose exec api whoami ? Pourquoi est-il préférable que l'API ne tourne pas en root ?
Node.
Au cas où de fuite de sécurité, ou d'injection malveillante non prise en charge, pour éviter qu'un intrus est accès à tout.

Q3. Que se serait-il passé sans le docker compose down -v de l'étape 2 ? Pourquoi ?
Il y aurait eu une erreur à l'étape 3 vu que le compose existe déjà.

Q4. Quelle était la taille de l'image de l'API avant et après ? Qu'est-ce qui explique la différence ?
La taille avant était de 65MB. Elle est maintenant de 64.3MB.
Je pense que la différence est du à la suppression de NPM.

Q5. Comparez les deux résultats. Où se trouvent les failles éventuelles, et menacent-elles les utilisateurs de DevBoard ? Pourquoi cela change-t-il l'urgence de la correction ?
Les failles sont cosées par minimatch et cross-spawn.
Elles ne menacent pas les utilisateurs de DevBoard vu qu'elles ne partent pas chez les utilisateurs.
Cela change que l'on ne va pas corriger ces failles à moins qu'elles posent problèmes lors du dévelopement de l'application.

Q6. Quels tags portent vos deux images ? D'où vient chacun, et pourquoi le v du tag Git a-t-il disparu ?
Mes deux images portent les tags latest, 1.0 et 1.0.0.
Latest vient du fait qu'il s'agit de la dernière version, 1.0 et 1.0.0 viennent de type=semver,pattern={{version}} et type=semver,pattern={{major}}.{{minor}} de notre workflow.
Le v disparait car on utilise le parser semver.

Q7. Pourquoi la publication sur GHCR n'a-t-elle demandé la création d'aucun secret ? Que se passerait-il si le job n'avait pas la permission packages: write ?
Car le job image a la permission write sur les packages.
Il y aurait eu besoin d'un secret

Q8. Quelle version affiche /api/health ? Pourquoi, alors que vous n'avez passé aucune variable d'environnement au lancement ?
/api/health affiche la version 1.0.0.
Car la version est resnsignée au niveau du build.

Q9. Quels paquets vulnérables Trivy a-t-il trouvés, avec quelle gravité et quelle version corrigée ? Retrouvez-vous les paquets signalés par npm audit ? Qu'est-ce qui a été publié pour l'API ?
body-parser (package.json), path-to-regexp (package.json), qs (package.json) avec severity high. Vu qu'ils ont plusieurs vulnérabilités, ils ont plusieurs versions corrigées qui dépendent de la vulnérabilité. Je prends donc la dernière. 
Dans l'ordre on a : 2.4.0, 8.0.0, et 6.10.3.

Q10. Quelles sont les trois sources surveillées par ce fichier ? Pourquoi est-il utile de surveiller aussi les actions GitHub, alors qu'elles sont désignées par une empreinte fixe ?
Les trois sources surveillées sont npm, docker, et github-action.
Pour vérifier si le repository a était mis à jour entre temps.

Q11. La branche test/scan-rouge contenait une version d'Express pleine de failles. Pourquoi Dependabot n'a-t-il émis aucune alerte ?
Car dependabot ne surveille que la branche main par défaut.

Q12. Quel verdict SonarQube Cloud a-t-il rendu, et pour quelle condition ? Pourquoi ESLint n'a-t-il rien signalé ? La fusion était-elle bloquée ?
Le verdict de SonarQube Cloud est:
Failed conditions
 C Reliability Rating on New Code (required ≥ A)
ESLint n'a rien signalé car le noveau code ne casse pas de règles techniquement.
La fusion n'est pas bloquée.
