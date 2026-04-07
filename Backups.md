All data is stored in the folder `STORAGE_DIR="./storage"`.
Configuration files are stored in `./etc/`.

It is recommended to stop the environment during the backup.

## Example backup script

```bash
make stop
rsync -a ./storage/ /backup/$(date +%Y%m%d-%H%M%S)/storage/
rsync -a ./etc/ /backup/$(date +%Y%m%d-%H%M%S)/etc/
make start
```

# Restoring backup

## To a new self-hosted server

```bash
git clone https://github.com/anyproto/any-sync-dockercompose.git
cd any-sync-dockercompose
cp .env.example .env
# Set the new server's external IP in .env:
sed -i 's|^EXTERNAL_LISTEN_HOSTS=.*|EXTERNAL_LISTEN_HOSTS="<NEW SERVER HOST OR IP>"|' .env
cp -rp path/to/backup/storage ./storage
chown -R <your current user> ./storage/
make start
```

## On an existing self-hosted server

```bash
cd any-sync-dockercompose
make stop
mv ./storage ./storage_old
cp -rp path/to/backup/storage ./storage
make start
```
