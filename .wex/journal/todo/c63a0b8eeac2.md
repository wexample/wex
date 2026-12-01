# Déploiement de stack : ce que le premier déploiement de markets a fait tomber

Opened: 2026-11-22
Updated: 2026-11-22
État : 2, 3, 4, 5, 6 (en partie), 7, 8, 10, 12 faits, actifs à la prochaine publication de wex ; 11 sans code (conséquence du 12) ; 9 et les secrets de stack renvoyés à la todo `3e8a5c1f9b72` ; 1 confié à un autre agent.
Author: agent:assistant (TRADING/master)

Premier déploiement de la stack TRADING (`markets` sur gitlab.wexample.com, hôte 151.80.23.108), le master servant d'ancre de stack (`AppWorkdir(MasterWorkdir, CodeBaseWorkdir)` + `stack:` dans sa config, à la place d'une app registry). Ce qui a coincé côté wex, du plus bloquant au moins grave.

## 1. Correctif non commité à relire et publier — composants de stack et contrôle de pipeline

`wex-addon-app`, non commité : `CiDeployJobDeploymentStep` et `CiDeployTokenDeploymentStep` reçoivent un `applies_to()` qui renvoie False quand l'app a `release.deployed_by`. Un composant de stack est déployé par le checkout de son ancre sur l'hôte, jamais par un job de son propre pipeline : sans ça, `_ensure_deployment_pipeline` refuse de le publier faute de job de déploiement (et `release/setup` le réclame). À tester, commiter, publier.

## 2. Infra avec `command` : jamais démarrée au premier déploiement

`StackDefinition.build_deploy_command` : un composant `kind: infra` avec une `command` (`app::db/dump`) exécute cette commande *à la place* de s'assurer qu'il tourne. Au tout premier déploiement le conteneur n'existe pas : `pg_dump failed: No such container: trader_postgres_prod_postgres`, la stack s'arrête là. Il a fallu `app::app/start` à la main sur l'hôte.
Attendu : démarrer d'abord (`app::app/start`, sans effet s'il tourne), puis la commande.

**Fait** : wex-addon-app 74be947 — `build_deploy_commands` : `app::app/start` puis la commande.

## 3. `app::app/start --app-path X` lancé hors du dossier de l'app

Depuis `/home/weeger` sur l'hôte : `⚠ Path does not match with an application directory structure: /home/weeger` puis `AttributeError: 'NoneType' object has no attribute 'get_config'`. Les conteneurs démarrent quand même : une étape post-démarrage résout l'app depuis le cwd au lieu de `--app-path`.

**Fait** : wex-core 714e1da + wex-addon-app 646bd82 — la commande attachée reçoit le `--app-path` de la commande cible.

## 4. Secrets en clair dans les logs

- Hôte, `/usr/lib/wex/tmp/logs/errors/*core::webhook-exec*` : la ligne `Command` contient le `--webhook-path` complet, donc `_token=<token du webhook>` en clair.
- Local, `release/setup` en échec (404 sur `POST /projects/:id/variables`) : le panneau « Request Details » affiche la `value` d'une variable pourtant `masked: True`.
Masquer `_token` dans les chemins logués, et les valeurs des variables masquées dans les panneaux d'erreur HTTP.

**Fait** : helpers fd8689c (`shell_mask_query_secrets`), app 5791300 (ligne `Command` des rapports d'erreur), api 1735625 (panneau « Request Details »), wex-core 9123fd3 (chemin logué par le webhook). Les anciens logs de l'hôte gardent les tokens : à purger.

## 5. `release/setup` : token créé sur l'hôte avant de savoir si le projet GitLab existe

Le pas « CI deploy token » génère et enregistre le token sur l'hôte, puis échoue en 404 sur le projet GitLab absent. Vérifier l'existence du projet d'abord (ou proposer de le créer, le pas « Git remote » pourrait le faire).

**Fait** : wex-addon-app 757dc8e — le projet GitLab est vérifié avant toute création de token sur l'hôte.

## 6. `release/setup` : secrets de l'hôte laissés vides ou par défaut

- `.wex/local/env.yml` sur l'hôte n'est écrit qu'avec `APP_ENV` ; les `vars:` `required: true` restent « no value for … » sans que setup les demande.
- Le `.env.local` Symfony de l'hôte est semé depuis les défauts du `.env` : `DATABASE_URL=postgresql://app:!ChangeMe!@127.0.0.1:5432/app`, `RABBITMQ_DSN` avec `!ChangeMe!`. Le check passe alors que l'app ne peut joindre ni sa base ni son broker.
Pour une stack, les mêmes secrets servent à plusieurs composants (mot de passe postgres → postgres, trader, `DATABASE_URL` du manager) : un endroit où l'ancre les tient et les distribue éviterait de les recopier à la main (fait ici depuis `master/.wex/local/prod-secrets.yml`).

**Fait en partie** : wex-addon-app 36033cf — « Host secrets » demande les `vars: required` absentes du fichier de l'hôte et les y ajoute (sans écraser) ; wex-addon-dev-php 637276f — le check « Symfony .env.local » échoue sur un `!ChangeMe!` restant. Les secrets communs à une stack sont renvoyés à la todo stack `3e8a5c1f9b72`.

## 7. wex mis à jour sur l'hôte, démon webhook resté sur l'ancien code

Hôte en 6.0.140 (`wex-addon-app` 32.3.0, sans `commands/stack/`) : le webhook répondait 500 sans log. Après `apt-get install --only-upgrade wex`, le démon `core::webhook/listen` (lancé le 5 octobre) tourne toujours l'ancien code jusqu'à son redémarrage manuel. Le pas « wex on the host » devrait redémarrer le démon après la mise à jour, ou le signaler.

**Fait** : wex-addon-app d2dde35 — le check « webhook » signale un démon lancé avant la dernière mise à jour de wex, avec la commande pour le relancer.

## 8. Release de l'ancre : push final rejeté si `main` a bougé pendant la release

Un commit poussé sur le master pendant sa release (#48158) : `git push origin main:main --follow-tags` → `[rejected] (fetch first)`, toute la release perdue au dernier pas. Le lock étant le seul changement de l'ancre, un fetch + rebase avant le push suffirait.

**Fait** : wex-addon-app 4fa32fd — fetch + rebase sur `main` distant avant le push (abandon propre en cas de conflit).

## 9. Ancre de stack = master

Le modèle marche sans toucher wex : master sur GitLab + checkout sur l'hôte (ne fait rien tourner), `AppWorkdir(MasterWorkdir, CodeBaseWorkdir)`, `stack:` + `release.runner.orchestrate` dans sa config, `deployed_by: markets` sur les composants. À envisager : que `MasterWorkdir` porte `release()` lui-même, et documenter ce modèle comme le générique. SYRTIS doit y migrer (le `stack:` de sa registry passe dans son master, la registry reste une app de données).

**Renvoyé** à la todo stack `3e8a5c1f9b72` (wex-addon-app) : changer de modèle d'ancre est une décision, pas un correctif.

## 10. Outil `commit` des agents : suppression non prise en compte

Une suppression `git rm` dont le dossier n'existe plus sur disque (`.wex/env/prod/docker/docker-compose.yml` de trader) : l'outil répond `nothing to commit`, qu'on lui passe le fichier ou le dossier. Commité à la main (`5cd6031`).

**Fait** : helpers 8bd544c — `git_commit_paths` garde une suppression déjà passée par `git rm` (présente dans HEAD seulement).

## 11. Migrations Doctrine jamais lancées au déploiement

Le manager (Symfony) est monté en 1.0.2 sur une base vide : `doctrine:migrations:status` → 38 nouvelles, 0 exécutée ; lancées à la main (`doctrine:migrations:migrate --no-interaction`). `release/deploy` d'une app Symfony devrait les jouer après le démarrage (ou le service symfony l'offrir comme hook de déploiement).

**Pas de code** : le hook `symfony::service/deploy` (migrations, `--no-interaction`) tourne déjà dans `release/deploy`, après le redémarrage. Le déploiement du manager s'est arrêté avant lui (`app::release/deploy --version 1.0.2` sorti en 1 à 13:03, très probablement FrankenPHP tombé, voir 12). Une fois le 12 réglé, un `release/deploy` normal les joue.

## 12. Variable passée vide au conteneur : échec muet

La compose du manager passe `MERCURE_JWT_SECRET=${MERCURE_JWT_SECRET}` ; absente du `.wex/local/env.yml` de l'hôte, docker la donne vide, le `{$MERCURE_JWT_SECRET:défaut}` du Caddyfile ne retombe pas sur son défaut, et FrankenPHP sort en 1 juste après « using config from file », sans rien loguer (l'erreur n'apparaît qu'avec `frankenphp validate`). `docker compose config` avertit pourtant « variable is not set » : la remonter comme échec (au moins pour les `vars: required`) au lieu de la laisser passer.

**Fait** : wex-addon-app 2e3b7cf — `app::config/build` lit l'avertissement de `docker compose config` : variable vide nommée à chaque démarrage, arrêt net si elle est `required`. Côté manager, déclarer `MERCURE_JWT_SECRET` dans ses `vars:` (`required: true`) la fait demander par `release/setup` et refuser au démarrage.
