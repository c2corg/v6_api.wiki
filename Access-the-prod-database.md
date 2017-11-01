## Backups

See https://github.com/c2corg/v6_api/wiki/Backup-the-prod-database

## Making manual changes in the prod database

```
ssh compose0.exoscale.infra.camptocamp.org
source /opt/c2corg-docker/server-list.env
cd /opt/c2corg-docker/composition/production/postgresql-main/
docker-compose exec --user postgres postgresql psql c2corg
```

## Making read-only requests (eg. select)

Prefer using the read-only DB replica:

```
ssh compose0.exoscale.infra.camptocamp.org
cd /opt/c2corg-docker/composition/production/postgresql-backup/
docker-compose exec --user postgres postgresql psql c2corg
```

To get results in a file:

```
ssh compose0.exoscale.infra.camptocamp.org
cd /opt/c2corg-docker/composition/production/postgresql-backup/
docker-compose exec --user postgres postgresql psql -tA -d c2corg -P pager=off -c "select count(*) from guidebook.routes" > /tmp/routes-count.txt
cat /tmp/routes-count.txt
```