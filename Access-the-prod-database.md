## Backups

See https://github.com/c2corg/v6_api/wiki/Backup-the-prod-database

## Making manual changes in the prod database

```
ssh compose0.exoscale.infra.camptocamp.org
source /opt/c2corg-docker/server-list.env
cd /opt/c2corg-docker/composition/production/postgresql-main/
docker-compose exec --user postgres postgresql psql c2corg
```