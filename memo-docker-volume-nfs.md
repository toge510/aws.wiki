Dockerfile

```
FROM nginx
RUN groupadd -g 601 appserver && useradd -u 501 -g appserver appserver
```

compose.yaml

```
services:
  nginx:
    build:
      dockerfile: ./Dockerfile
    volumes:
      - nfs-data:/home/data
volumes:
  nfs-data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=192.168.11.20,rw
      device: 192.168.11.20:/share
```