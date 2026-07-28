# bark-server-java

> Este proyecto es una implementación en Java de [bark-server](https://github.com/Finb/bark-server), basada en SpringBoot y [pushy](https://github.com/jchambers/pushy).

## Despliegue con Docker
``` sh
docker pull skywa1ker/bark-server-java:latest
```
``` sh
docker run -p 8081:8081 --name bark-java -v /data/bark/config:/data/bark/config -v /data/bark/log:/data/bark/log -v /data/bark/h2db:/data/bark/h2db --restart=always -d skywa1ker/bark-server-java:latest
```
