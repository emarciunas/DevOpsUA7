```
docker
docker pull
docker ps
docker image
docker image ls
cd ~/homework/
docker image ls
docker ps
which docker
docker info
docker pull nginx:alpine
docker images
docker ps
docker ps -a
docker compose ps
docker run -d nginx:alpine
docker ps
docker run --name nginx -p 8800:80 nginx
docker ps
docker ps -a
docker run nginx
docker ps
docker ps -a
docker run --name nginx01 -d -o 8800:80 nginx
docker run --name nginx01 -d -p 8800:80 nginx
docker ps -a
docker start
docker start --help
docker stop
docker stop --help
docker stop nginx01
docker start nginx01
docker run hello-world
docker ps -a
docker --help
docker rm --help
docker rm -f strange_neumann
docker ps -a
docker logs
docker logs nginx01
docker start
docker start nginx01
docker stop nginx01
docker rmi --help
docker ps -a
docker start nginx01
docker ps
docker exec -it nginx01 sh
docker attach nginx01
mkdir -p ~/homework/docker-mount
docker run -d --name nginx-inspect   -e APP_ENV=lab   -p 8081:80   -v ~/homework/docker-mount:/usr/share/nginx/html:ro   nginx
docker run -d --name nginx-inspect   -e APP_ENV=lab   -p 8800:80   -v ~/homework/docker-mount:/usr/share/nginx/html:ro   nginx
docker image inspect nginx --format '{{json .RootFS.Layers}}'
docker ps
docker ps -a
docker image inspect
docker image inspect nginx01
docker image inspect nginx1
docker image inspect nginx01
docker image inspect nginx:alpine
docker image inspect nginx:latest
docker image rm hello-world:latest
docker container inspect nginx01
ls
cd docker-mount/
ls
cd ..
cd 04
ls
cd ..
ls 03
ls 02
cd /usr
ls
cd /usr/share/
ls
ls -la
docker cp
docker cp --help
docker ps
cd ~/homework/
docker exec nginx01 ls /usr/share/nginx/html
docker exec nginx01 sh -c 'echo "<h1>Labas pasauli</h1>" > /usr/share/nginx/html/index.html'
docker exec -it nginx01 bash
docker stop nginx01
```
