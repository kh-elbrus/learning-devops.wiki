## Docker 

Remove all docker images 

```sh
... $ docker image rm $(docker images -q)
```

Remove all docker containers

```sh
... $ docker rm $(docker ps -q -a)
```