## Before you start

All commands run on the composition management server, as the user that owns the repository:

```
ssh <user_id>@compose0.exoscale.infra.camptocamp.org
cd /opt/c2corg-docker
```

* `/opt/c2corg-docker` is the [v6-docker-compose](https://github.com/c2corg/v6-docker-compose) repository. It is full of credentials: please don't clone it elsewhere.
* `composition/production/` has one directory per production server (`api0`, `api1`, `api2`, `workers`, `ui0`, `ui1`, `images0`, `images1`, `tracking`, …). `api1` and `api2` share the `api0/docker-compose.yml` file (symlinks).
* Each directory has a hidden `.env` file that sets `DOCKER_HOST`, so `docker-compose` talks to the right remote Docker daemon. The plain `docker` command does **not** read `.env`: prefix it, e.g. `DOCKER_HOST=$(grep ^DOCKER_HOST= .env | cut -d= -f2) docker ps`.
* `server-list.env` holds the server addresses **and the API version**. Every compose file uses these variables, so always `source /opt/c2corg-docker/server-list.env` first, and again after editing it.
* Follow the HAProxy backends on http://www.camptocamp.org:8008/stats during the upgrade.

## The API version lives in one place

The API image (`ghcr.io/c2corg/v6_api`) is used by:

* the `api` service of `api0`, `api1`, `api2`;
* the `syncer` (Elasticsearch sync) and `scheduler` (background jobs) services of `workers`.

All of them read `API_VERSION` from `server-list.env`. **Do not write a version in the `docker-compose.yml` files.** Upgrading the API means upgrading all of them, workers included.

## Most common use case: new API version, no database model change

```
cd /opt/c2corg-docker

# 1. set the new version
vi server-list.env          # export API_VERSION='v6.x.y'

# 2. IMPORTANT: (re)load it. A shell that sourced the file before the edit
#    still holds the old version.
source server-list.env
echo $API_VERSION

# 3. api0
cd composition/production/api0
docker-compose config | grep "image: ghcr.io/c2corg/v6_api"   # must show the new version
docker-compose pull api
docker-compose exec -T api touch maintenance_mode.txt </dev/null   # /health answers 404, HAProxy stops sending requests; -T and </dev/null keep exec from swallowing the rest of a pasted block
sleep 10                                              # let HAProxy mark it DOWN and in-flight requests finish
docker-compose up -d --no-deps api                   # recreate only the api container
docker-compose ps
```

Wait until the backend is UP again on the stats page, then do the same for `api1` and `api2`:

```
cd ../api1
docker-compose pull api
docker-compose exec -T api touch maintenance_mode.txt </dev/null
sleep 10
docker-compose up -d --no-deps api
docker-compose ps

cd ../api2
docker-compose pull api
docker-compose exec -T api touch maintenance_mode.txt </dev/null
sleep 10
docker-compose up -d --no-deps api
docker-compose ps
```

Then the workers:

```
cd ../workers
docker-compose pull syncer scheduler
docker-compose up -d --no-deps syncer scheduler
docker-compose ps                      # both "Up", not restarting
docker-compose logs --tail 20 syncer   # must end with "Waiting on messages"
```

Commit (name the file: never `git add .`, untracked backup files hold secrets):

```
cd /opt/c2corg-docker
git add server-list.env && git commit -m "api v6.x.y"
```

A last eye on http://www.camptocamp.org:8008/stats, and time to have a beer :beer:

### Rollback

The previous image stays on each host. Override the version for one command, in each directory you already upgraded:

```
API_VERSION=v6.x.(y-1) docker-compose up -d --no-deps api                 # api0, api1, api2
API_VERSION=v6.x.(y-1) docker-compose up -d --no-deps syncer scheduler    # workers
```

Then put the old version back in `server-list.env` and commit.

## When the database model changes

Back up the database first: [Backup the prod database](https://github.com/c2corg/v6_api/wiki/Backup-the-prod-database).

Run the migration with the new image, from `api0`, after the `pull` and before recreating any container:

```
cd /opt/c2corg-docker/composition/production/api0
docker-compose run --rm --no-deps api alembic upgrade head
```

Then continue with the maintenance mode / `up -d` steps above. Old API containers keep running against the new schema until they are recreated, so keep the window short.

## Clean old images

The hosts have small disks. After an upgrade, remove old API images on each host, but **keep the previous version** for a rollback. Never remove images on the PostgreSQL, Redis or Discourse servers.

```
cd /opt/c2corg-docker/composition/production/api0     # then api1, api2, workers
H=$(grep ^DOCKER_HOST= .env | cut -d= -f2)
DOCKER_HOST=$H docker images ghcr.io/c2corg/v6_api
DOCKER_HOST=$H docker rmi ghcr.io/c2corg/v6_api:<old tag>    # one per old tag
DOCKER_HOST=$H docker rmi $(DOCKER_HOST=$H docker images -q -f dangling=true)
```

`docker rmi` without `-f` refuses to remove an image that a container still uses, so this is safe for running services.

Prefer this to `spotify/docker-gc`: it needs no extra image. These hosts run Docker 1.12, which fails to pull some Docker Hub images (`missing signature key`).

## Other services

These services keep their image version in their own `docker-compose.yml`. Shared files (symlinks) mean one edit covers both hosts. Always `source /opt/c2corg-docker/server-list.env` first.

| Service | Directories | Service name | Image | Health check (HAProxy) |
|---|---|---|---|---|
| UI | `ui0`, `ui1` (one shared file) | `ui` | `c2corg/c2c_ui` | `/health` |
| Images | `images0`, `images1` (one shared file) | `images` | `c2corg/v6_images` | `/ping` |
| Tracking | `tracking` (single instance, ui1 host) | `tracking` | `c2corg/c2c_tracking` | `/health` |

### UI and images (two hosts, no downtime)

Neither has a maintenance mode: HAProxy notices the recreated host is DOWN within ~6 s and sends traffic to the other one. Do one host at a time and wait until it is UP again on the stats page before the next.

```
cd /opt/c2corg-docker/composition/production/ui0     # or images0
vi docker-compose.yml                                 # image: 'c2corg/c2c_ui:v7.x.y'
docker-compose config | grep "image: c2corg/"         # check the new version
docker-compose pull ui                                # or: images
docker-compose up -d --no-deps ui
docker-compose ps
docker-compose logs --tail 20 ui

# wait for ui0 UP on the stats page, then
cd ../ui1                                             # or images1
docker-compose pull ui
docker-compose up -d --no-deps ui
docker-compose ps

cd /opt/c2corg-docker
git add composition/production/ui0/docker-compose.yml && git commit -m "ui v7.x.y"
```

For images, also check the logs for S3 errors after the recreate (`sos-ch-dk-2.exo.io`): the container uses the `dns:` resolvers listed in the compose file to reach S3.

### Tracking (single instance, short downtime)

Tracking must never run twice (webhooks and background sync). It has its own composition on the ui1 host; never add it back to the ui compose file. An upgrade means ~10–15 s of downtime. Tracking applies its own database migrations on start.

```
cd /opt/c2corg-docker/composition/production/tracking
vi docker-compose.yml                                 # image: 'c2corg/c2c_tracking:v2.x.y'
docker-compose pull tracking
docker-compose up -d tracking
docker-compose logs --tail 20 tracking                # "Server is running on port 8082", webhook subscriptions found

cd /opt/c2corg-docker
git add composition/production/tracking/docker-compose.yml && git commit -m "tracking v2.x.y"
```

Rollback for all three: put the previous version back in the file, then `pull` (the old image is usually still on the host) and `up -d --no-deps <service>`.
