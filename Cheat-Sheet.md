## Docker 

Install docker into a docker container

```sh
$ sudo docker run -p <PORT>:<PORT> -d -v /var/run/docker.sock:/var/run/docker.sock <docker-image>/<docker-image>
$ docker exec -it --user root <container id> /bin/bash
$ curl https://get.docker.com/ > dockerinstall && chmod 777 dockerinstall && ./dockerinstall
```

Stop docker containers

```sh
$ docker stop $(docker ps -q -a)
```

Remove all docker containers

```sh
$ docker rm $(docker ps -q -a)
```

Remove all docker images 

```sh
$ docker image rm $(docker images -q)
```
