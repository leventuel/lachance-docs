# Protection Authentik — lachance.app

## Objectif

Protéger la core app `lachance.app` avec Authentik via Traefik ForwardAuth.

---

## Architecture

Internet
→ Traefik
→ Authentik ForwardAuth
→ lachance-core

---

## Provider Authentik

Type :
- Proxy Provider
- Forward auth (application)

Nom :
- lachance-core

Hôte externe :
- https://lachance.app

Flux d'authentification :
- default-authentication-flow

Flux d'autorisation :
- default-provider-authorization-implicit-consent

---

## Application Authentik

Nom :
- lachance-core

Slug :
- lachance-core

URL de lancement :
- https://lachance.app

Provider lié :
- lachance-core

---

## Outpost

Outpost utilisé :
- authentik Embedded Outpost

Application assignée :
- lachance-core

---

## Middleware Traefik

Ajouté dans :
- /opt/lachance/core/docker-compose.yml

Labels :

- traefik.http.middlewares.lachance-auth.forwardauth.address=http://lachance-authentik-server:9000/outpost.goauthentik.io/auth/traefik

- traefik.http.routers.core.middlewares=lachance-auth@docker

---

## Smoke tests validés

- Redirection vers login Authentik
- Login fonctionnel
- Retour automatique vers lachance.app
- Session persistante
- Dashboard accessible après login
- HTTPS valide
- Containers stables
- Aucun restart loop

---

## Rollback

Retirer les labels middleware dans :

/opt/lachance/core/docker-compose.yml

Puis :

docker compose up -d

Ou restaurer backup :

/opt/lachance/backups/2026-05-23-2019-core-auth-protected
