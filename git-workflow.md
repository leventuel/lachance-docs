# Workflow Git — lachance.app

## Principe

Git sert à versionner :
- le code;
- les templates;
- la documentation;
- les fichiers de configuration non sensibles.

Git ne remplace pas les backups.

Git ne doit jamais contenir :
- .env
- secrets
- bases SQLite réelles
- uploads
- backups
- certificats
- clés privées
- acme.json

## Règle avant chaque changement

Toujours commencer par :

```bash
git status
```

## Règle après chaque changement stable

Quand le changement est testé :

```bash
git add .
git commit -m "Message clair"
git push
```

## Vérifications importantes

Avant un push :

```bash
git status
```

Et si une app est déployée :

```bash
docker compose config
docker ps
docker logs NOM_CONTAINER --tail=50
curl https://DOMAINE/health
```

## Règles importantes

- petits commits
- une idée par commit
- pas de secrets dans Git
- pas d’auto deploy
- review humaine obligatoire
