:warning: be sure of what you are doing!

```sh
# Connect
ssh compose0.exoscale.infra.camptocamp.org
source /opt/c2corg-docker/server-list.env
cd /opt/c2corg-docker/composition/production/postgresql-main/

# Check old value
docker-compose exec --user postgres postgresql psql -tA -d c2corg -P pager=off -c "SELECT email FROM users.user WHERE id=<N>"

# Update
docker-compose exec --user postgres postgresql psql -tA -d c2corg -P pager=off -c "UPDATE users.user SET email = 'new@mail.com' WHERE id=<N>"
```
