## Slow indexing

Check ``last_update`` date in table ``guidebook.es_sync_status``.

## Restart indexation

```bash
ssh compose0.exoscale.infra.camptocamp.org
source /opt/c2corg-docker/server-list.env
cd /opt/c2corg-docker/composition/production/workers/

# check what's going on
docker-compose logs -t syncer

# restart syncer
docker-compose restart syncer
```