Q1. Que contient la configuration générée dans le conteneur, aux lignes listen et proxy_pass ? Pourquoi $proxy_host n'a-t-il pas été remplacé ?
listen 80; et proxy_pass http://api:3000;
Car il ne respecte pas la même casse que les deux autres (${PORT} est entre crochets alors que $proxy_host a juste $)

Q2. À quoi servent les valeurs par défaut ajoutées dans le Dockerfile ? Que se passerait-il sans elles dans le job e2e de la CI ?
Elles sont là au pour que le conteneur puisse démarer sans configuration au préalable par rapport à ces valeurs ou à éviter le plantage si des valeurs manquent.
${PORT} et ${API_UPSTREAM} serait remplacés par des strings vide vu qu'il n'y a pas de valeurs par défaut ce qui provoquerait un crash.

Q3. Pourquoi faire tourner le runner avec un utilisateur dédié ? Pourquoi cette précaution ne suffit-elle pas, si cet utilisateur appartient au groupe docker ?
Cela limite les dégats en cas de panne.
Car il sagirait de l'équivalent pour cet utilisateur de lui donner root vu que docker tourne en tant que root.

Q4. Votre VM n'est pas joignable depuis Internet, et vous n'avez ouvert aucun port. Comment le runner reçoit-il quand même les jobs à exécuter ?
Car c'est le runner lui même qui contact github et non l'inverse.

Q5. Quelle version affiche le pied de page du staging ? À quel commit correspond-elle (git log --oneline -1 sur main) ?
La version affichée est API version sha-c917d37.
Elle correspond au commit 349fffa (HEAD -> main, origin/main, origin/HEAD) Merge pull request #27 from juliencongras/docker/front-configurable

Q6. Après la seconde fusion, les tâches créées avant sont-elles toujours là ? Pourquoi ?
Oui, car le volume n'a pas était touché.

Q7. Pourquoi le job de staging vérifie-t-il la version avec curl, alors que docker compose up --wait a déjà réussi ?

Q8. Pourquoi crée-t-on les services avec le tag main, et non avec 1.0.0 ?

Q9. Pourquoi faut-il PORT = 10000 sur les deux services ? Comment le front tient-il compte de cette valeur ?
Le front tient compte de cette valeur en lisant la variable d'envronement PORT.

Q10. Les tâches que vous aviez créées en production avant la v1.1.0 sont-elles toujours là ? Pourquoi ? Que faudrait-il à une vraie application pour garder ses données ?
Non, elles ne sont plus là.
Il faudrait une base de données dédiée.

Q11. Combien de temps a duré le retour arrière, comparé à la publication de la v1.2.0 ? Pourquoi cette différence ? Pourquoi publier 1.2.1 plutôt que de republier une 1.2.0 corrigée ?
Car on fait une correction de bug, donc on incrément le troisième chiffre de 1.

Q12. Selon vous, un retour arrière vers la version 1.0.0 fonctionnerait-il ? Justifiez à partir de ce que vous avez modifié en partie 1.

