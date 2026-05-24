# Procédure backup / rollback — lachance.app

## Principe

Avant tout changement important, créer un backup daté.

Un changement important inclut :
- modification d’un docker-compose.yml;
- modification d’un .env;
- mise à jour d’une app;
- ajout d’un service;
- changement Traefik;
- changement Authentik;
- migration de données;
- suppression de fichiers.

## Format des backups

Dossier principal :

/opt/lachance/backups

Format recommandé :

/opt/lachance/backups/YYYY-MM-DD-HHMM-nom-du-service

Exemple :

/opt/lachance/backups/2026-05-18-2145-core

## Backup minimal d’une app

Pour une app située dans :

/opt/lachance/apps/NOMAPP

Créer un backup :

mkdir -p /opt/lachance/backups/$(date +%F-%H%M)-NOMAPP

Copier les fichiers importants :

cp -a /opt/lachance/apps/NOMAPP /opt/lachance/backups/$(date +%F-%H%M)-NOMAPP/

## Backup recommandé avant changement

Utiliser une variable pour éviter les erreurs :

STAMP=$(date +%F-%H%M)
APP=NOMAPP
mkdir -p /opt/lachance/backups/$STAMP-$APP
cp -a /opt/lachance/apps/$APP /opt/lachance/backups/$STAMP-$APP/

## Backup infra Traefik

Avant modification Traefik :

STAMP=$(date +%F-%H%M)
mkdir -p /opt/lachance/backups/$STAMP-traefik
cp -a /opt/lachance/infra/traefik /opt/lachance/backups/$STAMP-traefik/

## Backup Authentik

Avant modification Authentik :

STAMP=$(date +%F-%H%M)
mkdir -p /opt/lachance/backups/$STAMP-authentik
cp -a /opt/lachance/infra/authentik /opt/lachance/backups/$STAMP-authentik/

## Ce qu’un backup doit contenir

Pour une app :
- docker-compose.yml
- Dockerfile
- .env
- app/
- templates/
- static/
- data/
- README.md

Pour Traefik :
- docker-compose.yml
- acme.json
- fichiers de configuration éventuels

Pour Authentik :
- docker-compose.yml
- .env
- volumes/données selon structure finale

## Rollback simple d’une app

Arrêter l’app actuelle :

cd /opt/lachance/apps/NOMAPP
docker compose down

Renommer l’app actuelle :

mv /opt/lachance/apps/NOMAPP /opt/lachance/apps/NOMAPP.bad.$(date +%F-%H%M)

Restaurer le backup :

cp -a /opt/lachance/backups/BACKUP-DATE-NOMAPP/NOMAPP /opt/lachance/apps/NOMAPP

Redémarrer :

cd /opt/lachance/apps/NOMAPP
docker compose up -d

Vérifier :

docker compose config
docker ps
docker logs lachance-NOMAPP --tail=100
curl -I https://lachance.app/NOMAPP

## Smoke tests après changement

Toujours vérifier :

docker compose config
docker ps
docker logs NOM_CONTAINER --tail=100
curl -I https://lachance.app
curl -I https://auth.lachance.app

Selon l’app :

curl -I https://lachance.app/NOMAPP
curl https://lachance.app/NOMAPP/health

## Règles critiques

Ne jamais :
- modifier une app sans backup si elle contient des données;
- modifier Traefik sans backup;
- modifier Authentik sans backup;
- supprimer un dossier directement sans l’avoir renommé ou archivé;
- faire confiance à un rollback non testé.

Toujours :
- garder la version précédente au moins temporairement;
- vérifier les logs;
- tester HTTPS;
- tester le redémarrage;
- documenter tout écart important.

## Note importante

Git n’est pas un backup complet.

Git protège :
- le code;
- l’historique;
- les fichiers texte.

Git ne protège pas automatiquement :
- les .env;
- les bases SQLite;
- les uploads;
- acme.json;
- les volumes Docker;
- les données Authentik.
