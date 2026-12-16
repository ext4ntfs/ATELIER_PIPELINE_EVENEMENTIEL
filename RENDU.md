# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : … · **Dépôt** : … · **Release** : `v1.0.0`

---

## 1. Rôle API — @Ahlan06

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> Le dépôt est accepté et le traitement continue en arrière-plan.
> Le worker doit encore analyser le fichier.
> Le client conserve le job_id et consulte /status/<job_id> jusqu'à DONE ou FAILED.

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> L'API stocke le fichier dans S3, puis écrit PENDING dans DynamoDB.
> Elle publie ensuite le message dans SQS.
> Sinon, le worker pourrait écrire DONE avant que l'API ne le remplace par PENDING.

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> En Compose, l'API utilise les variables d'environnement.
> En Swarm, elle lit les secrets dans /run/secrets/.
> Le repli permet les tests et le développement sans secrets Swarm.

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> Avant, les dépendances étaient installées dans l'image Python complète.
> Après, l'image slim copie le virtualenv du builder sans ses couches de construction.
> Python et les dépendances comme boto3 et botocore occupent encore de l'espace.
> Taille totale : 1.75 GB avant, 264 MB apres.

```text
AVANT (image python complete, root)
0B	CMD ["gunicorn" "--bind" "0.0.0.0:8000" "--w…
0B	EXPOSE 8000/tcp
16.4kB	COPY app.py . # buildkit
79.3MB	RUN |1 APP_VERSION=1.0.0 /bin/sh -c pip inst…
12.3kB	COPY requirements.txt . # buildkit
8.19kB	WORKDIR /app
0B	ENV APP_VERSION=1.0.0
0B	ARG APP_VERSION=1.0.0

APRES (multi-stage slim, user 10001)
0B	CMD ["gunicorn" "--bind" "0.0.0.0:8000" "--w…
0B	HEALTHCHECK {Test:[CMD python -c import urll…
0B	EXPOSE 8000/tcp
0B	USER 10001
16.4kB	COPY app.py . # buildkit
61.1MB	COPY /opt/venv /opt/venv # buildkit
8.19kB	WORKDIR /app
49.2kB	RUN |1 APP_VERSION=1.0.0 /bin/sh -c useradd …
api-apres 264MB
api-avant 1.75GB
```

---

## 2. Rôle Worker — @mk-rz75

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

>  Le message n'ayant pas été supprimé, SQS le rend de nouveau visible à la fin du délai de visibilité et un autre worker (ou le même après redémarrage) le récupère. Le fichier n'est pas perdu puisqu'il reste stocké dans S3. Le job peut donc être traité deux fois, mais ce n'est pas gênant : `put_item` écrase l'item avec exactement le même résultat (même SHA-256, mêmes compteurs), le traitement est idempotent.

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> Une erreur définitive ne disparaîtra pas en réessayant : si l'objet S3 n'existe pas (`NoSuchKey`), on écrit `FAILED` avec le message d'erreur et on supprime le message. Une erreur passagère peut se résoudre seule : par exemple Floci qui ne répond pas pendant quelques secondes. Dans ce cas on remet la visibilité du message à 0 pour qu'il soit retenté ; un message vraiment illisible (JSON invalide) échoue à chaque fois et SQS l'envoie dans `jobs-dlq` après 3 réceptions, sans bloquer les autres.

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> Avec le long polling, l'appel reste ouvert jusqu'à 10 s et SQS répond dès qu'un message arrive. On évite des dizaines d'appels vides par minute quand la file est vide, et un nouveau dépôt est pris en charge immédiatement au lieu d'attendre la fin d'un `sleep`. Ça limite aussi le temps d'arrêt : sur SIGTERM, le worker sort au plus tard à la fin de l'attente en cours (mesuré : 5 s).

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> Quand un replica reçoit un message, SQS le masque aux autres consommateurs pendant le délai de visibilité : l'autre replica ne peut pas le recevoir tant qu'il n'est pas supprimé ou que le délai n'a pas expiré. Les deux replicas se répartissent donc les messages. Requête : `sum by (instance) (rate(jobs_processed_total[1m]))` affiche une courbe par replica, et la somme des deux correspond au débit total du pipeline.

## 3. Rôle Plateforme — @…

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

> …

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

> …

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

> …

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

> …

## 4. Rôle CI & Ops — @…

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

> …

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ? (Indice : que vaut un job *sauté* pour GitHub ?)

> …

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

> …

**Q4.** Collez une capture (ou la requête PromQL) du panel Grafana le plus utile pendant `./scripts/load.sh`, et expliquez ce qu'il montre.

> …

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> …

**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> …

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> …

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> …

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #… |
| PR de correction | #… |
| Détecté à / résolu à | … / … |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> …

**Chronologie** :

| Heure | Événement |
|---|---|
| | |

**Cause racine** (les « 5 pourquoi ») :

> …

**Ce qui a bien marché / ce qui a mal marché** :

> …

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [ ] …

