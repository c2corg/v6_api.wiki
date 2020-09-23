```bash
# Connect
ssh <username>@compose0.exoscale.infra.camptocamp.org

# Is it useful ? 
source /opt/c2corg-docker/server-list.env 

# go to forum folder
cd /opt/c2corg-docker/composition/production/discourse/

# Set forum address as docker host (Marc, can you confirm?)
export DOCKER_HOST=tcp://159.100.253.91:2376

# connect to forum docker 
docker exec -it c2corg_discourse bash

# go to discourse folder
cd /var/www/discourse/

# Launch the script
rake admin:create

# And ... fail with this message : 
# PG::ConnectionBad: FATAL:  remaining connection slots are reserved for non-replication superuser connections
# 1 of 100 tries succeed. But after entering user's mail, script initiates a new
# connection that fails with the same message. Regarding the failure ratio, I'll 
# have to try 10,000 times... Have to find another solution....
```