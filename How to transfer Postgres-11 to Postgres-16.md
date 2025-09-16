# How to transfer Postgres-11 to Postgres-16
## From Old server-( Postgres-11 )- down all services
### Step: 1 First take backup of your old data- Run following command to your old-11 postgres container
```
docker compose exec -T postgres sh -c 'env PGPASSWORD="$POSTGRES_PASSWORD" pg_dumpall -U "$POSTGRES_USER" -w -f /tmp/all.sql'
```
### Step 2: Check the backup is generated or not
```
docker compose exec -T postgres ls -lh /tmp/all.sql
```
### Step 3: Copy backup from container to local server
```
docker cp docker cp alfresco-postgres-1:/tmp/all.sql ~/alfresco-Docker-compose/alfresco/all.sql
```
### Step 4: Tar the alfresco data 
```
tar -cvf alfresco.tar.gz alfresco_data/
```
###################################################################################################################################

## From New server ( Postgres-16 )
### Step 5: Copy all.sql and alfresco.tar.gz to new server
### Step 6: down all services
```
docker compose down 
```
### Step 7: Backup postgres-16 first 
```
docker compose exec -T postgres bash -lc \
  'pg_dump -U alfresco -d alfresco -Fc -f /tmp/alfresco.backup && ls -lh /tmp/alfresco.backup'
```
### Step 8: Drop & recreate the target database
```
# terminate any leftover sessions
docker compose exec -T postgres psql -U alfresco -d postgres -c \
"SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='alfresco';"

# drop and recreate empty DB
docker compose exec -T postgres psql -U alfresco -d postgres -c "DROP DATABASE IF EXISTS alfresco;"
docker compose exec -T postgres psql -U alfresco -d postgres -c "CREATE DATABASE alfresco OWNER alfresco;"
```
### Step 9: Restore your old PG-11 dump
```
cat ./all.sql | docker compose exec -T postgres bash -lc \
"psql \$psql_opts -U alfresco -d postgres"
```

### Step 10: Reset the password locally (no host, so no password needed)
```
# reset password while connected via the local socket
docker compose exec -T postgres psql -U alfresco -d postgres -c \
  "ALTER ROLE alfresco WITH LOGIN PASSWORD 'alfresco';"
```
### Step-11: give permission to logs directory as alfresco user(33000:33000)
```
sudo chown -R 33000:33000 /root/volumes/logs
```
### Step 12 : untar the current file
```
tar -xvf alfresco.tar.gz
```
### Step 13: Start all services
```
docker compose up -d 
```
