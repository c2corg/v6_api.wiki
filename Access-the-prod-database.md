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

## Remove archived contents that violate terms of use

Connect to the prod database (the main one, not the read-only replica!):
```
ssh compose0.exoscale.infra.camptocamp.org
source /opt/c2corg-docker/server-list.env
cd /opt/c2corg-docker/composition/production/postgresql-main/
```
Run the UPDATE SQL query, adapting the document id and version ids:
``` 
# For https://www.camptocamp.org/routes/version/<document id>/<lang>/<version id>

docker-compose exec --user postgres postgresql psql -d c2corg -c "update guidebook.documents_locales_archives set description = '_This content has been removed because it was not consistent with Camptocamp''s terms of use._' where id in (select distinct document_locales_archive_id from guidebook.documents_versions where document_id = <document id> and lang = '<lang>' and id in (<version id1, version id2, etc.>))"
```
Check the changes:
```
docker-compose exec --user postgres postgresql psql -d c2corg -c "select document_id, description from guidebook.documents_locales_archives where id in (select distinct document_locales_archive_id from guidebook.documents_versions where document_id = <document id> and lang = '<lang>' and id in (<version id1, version id2, etc.>))"
```

## Merging user accounts

For both spammers and anonymized users.

```
cd /opt/c2corg-docker/composition/production/api0/
docker-compose run --rm api .build/venv/bin/python c2corg_api/scripts/admin/merge_users.py <source id> <target id>
```

where `source_id` is the account to merge and `target_id` the account to keep.

The "compte fermé" account id is 811780.