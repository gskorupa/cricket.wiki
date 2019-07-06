# Dockerized 

## Run microsite using Docker


```
docker run -e CRICKET_URL=https://mydomain.com:7070 -e CRICKET_SSL=TLS -p 7070:7070 gskorupa/cricket-microsite:latest -d
```

## Copy database backup files to the host

```
docker cp IMAGE_NAME:/cricket/work/backup/ ./destination_folder
```