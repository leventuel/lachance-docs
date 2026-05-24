# Conventions lachance.app

## Philosophie générale

lachance.app est un écosystème personnel d’applications auto-hébergées.

Priorités :
- simplicité;
- stabilité;
- sécurité;
- maintenance facile;
- rollback facile;
- compatibilité avec vibecoding et Claude Code plus tard.

Le projet doit éviter :
- complexité prématurée;
- microservices inutiles;
- automatisation dangereuse;
- refactors massifs;
- dépendances non nécessaires.

## Stack officielle

OS :
- Ubuntu 24.04 LTS

Infra :
- Docker
- Docker Compose
- Traefik v3
- Authentik

Apps :
- FastAPI
- HTML
- Tailwind
- HTMX
- SQLite par défaut

Base de données :
- SQLite par défaut
- Postgres seulement si le besoin est clair

Mobile :
- PWA
- iPhone-first

## Structure principale

/opt/lachance
├── apps
├── backups
├── core
├── docs
├── generated
└── infra

## Rôle des dossiers

apps :
- applications personnelles déployées

core :
- dashboard principal lachance.app

infra :
- Traefik, Authentik et services d’infrastructure

backups :
- sauvegardes et archives de rollback

generated :
- ZIP générés ou fichiers temporaires de génération

docs :
- conventions, notes techniques, procédures

## Réseau Docker

Réseau partagé :
- lachance

Règles :
- utiliser le réseau lachance seulement quand nécessaire;
- ne pas exposer de ports publics sauf 80/443 via Traefik;
- ne pas publier de ports directs pour les apps;
- Traefik route vers les containers via labels Docker.

## Nommage Docker

Containers :
- lachance-traefik
- lachance-authentik-server
- lachance-authentik-worker
- lachance-core
- lachance-NOMAPP

Volumes :
- lachance_traefik_letsencrypt
- lachance_authentik_db
- lachance_NOMAPP_data

Compose projects :
- noms simples et explicites;
- éviter les noms générés aléatoires.

## Routes

Domaine principal :
- https://lachance.app

Authentik :
- https://auth.lachance.app

Apps :
- routes courtes préférées;
- exemple : /budget, /notes, /audio, /journal

Éviter :
- /apps/budget
- /services/budget
- sous-domaines multiples inutiles

## Git et secrets

Règles :
- repos privés;
- aucun secret dans Git;
- utiliser .env;
- fournir .env.example;
- ne jamais committer acme.json;
- ne jamais committer fichiers de clés;
- ne jamais committer bases SQLite réelles;
- ne jamais committer uploads personnels.

## .gitignore standard

À inclure dans chaque repo quand applicable :

.env
*.env
*.db
*.sqlite
*.sqlite3
uploads/
backups/
generated/
certs/
acme.json
*.pem
*.key
*.crt
*.zip
__pycache__/
.pytest_cache/
.venv/
node_modules/
.DS_Store

## Structure type d’une app

NOMAPP
├── app/
├── static/
├── templates/
├── data/
├── Dockerfile
├── docker-compose.yml
├── README.md
├── .env.example
├── .gitignore
├── manifest.json
└── icon.png

## Règles app

Chaque app doit idéalement :
- faire une chose;
- avoir un seul container;
- avoir une seule route;
- avoir un volume de données clair;
- avoir un README;
- avoir une procédure de backup;
- avoir une procédure de rollback;
- avoir des smoke tests.

## Règles sécurité

Toujours :
- ports publics seulement via Traefik;
- secrets hors code;
- permissions minimales;
- validation des inputs;
- Docker socket jamais exposé aux apps;
- pas de container privileged;
- pas d’accès root aux agents IA;
- pas de wildcard CORS sans raison.

## Workflow de changement

Avant changement :
1. comprendre l’état actuel;
2. identifier les fichiers touchés;
3. faire backup si nécessaire;
4. appliquer le plus petit changement possible.

Après changement :
1. docker compose config;
2. docker ps;
3. docker logs;
4. curl local ou HTTPS;
5. test navigateur;
6. test restart si nécessaire.

## Commandes de vérification fréquentes

Lister containers :

docker ps

Voir tous les containers :

docker ps -a

Voir les réseaux :

docker network ls

Voir les logs Traefik :

docker logs lachance-traefik --tail=100

Tester HTTPS :

curl -I https://lachance.app
curl -I https://auth.lachance.app

Tester config compose :

docker compose config

## Règle anti-chaos

Ne jamais faire confiance aveuglément à un YAML généré par IA.

Toujours vérifier :
- ports exposés;
- volumes;
- networks;
- labels Traefik;
- secrets;
- noms de containers;
- chemins absolus;
- compatibilité avec l’architecture existante.

## Rollback

Tout changement important doit avoir :
- backup avant;
- commande de restauration;
- moyen de revenir au container précédent;
- test après rollback.

## Authentik

Authentik sera installé plus tard sous :
- https://auth.lachance.app

Il ne faut pas installer Authentik avant d’avoir :
- conventions minimales;
- stratégie backup;
- stratégie secrets;
- procédure de rollback.
