# 4 paskaita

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
docker create --name life alpine sleep 300
docker ps -a
docker start life
docker ps -a
docker pause life
docker ps -a
docker unpause life
docker ps -a
docker restart life
docker ps -a
docker stop life
docker ps -a
docker run -d --name stoptest alpine sleep 300
time docker stop stoptest
docker run -d --name killtest alpine sleep 300
time docker kill killtest

docker run --rm alpine echo hello
docker ps -a
docker run --name failer alpine sh -c 'exit 3'
docker ps -a
docker inspect -f '{{.State.ExitCode}}' failer
docker run ubuntu
docker run -it ubuntu
```

## 6 uzduotis


```
docker create --name life alpine sleep 300
docker ps -a
docker start life
docker ps -a
docker pause life
docker ps -a
docker unpause life
docker ps -a
docker restart life
docker ps -a
docker stop life
docker ps -a
docker run -d --name stoptest alpine sleep 300
time docker stop stoptest
docker run -d --name killtest alpine sleep 300
time docker kill killtest
```
***Kodėl stop trunka apie 10 s? docker stop pirmiausia siunčia SIGTERM, tai yra mandagų prašymą baigti darbą. Tada laukia 10 s (numatytasis timeout). Jei procesas nesibaigė, siunčia SIGKILL, kurio užblokuoti neįmanoma. sleep kaip PID 1 neturi SIGTERM tvarkyklės, todėl signalo ignoruoja ir laukia, kol praeis 10 s. kill iškart siunčia SIGKILL, todėl komanda baigiasi akimirksniu.***

## 7. Exit codes and --rm

```
docker run --rm alpine echo hello
docker ps -a
docker run --name failer alpine sh -c 'exit 3'
docker ps -a
docker inspect -f '{{.State.ExitCode}}' failer
docker run ubuntu
docker run -it ubuntu
```
***Kodėl docker run ubuntu iškart baigiasi? Ubuntu image numatytoji komanda yra bash. Bash be terminalo (stdin) neturi ko skaityti, todėl iškart baigia darbą. Pagrindinis procesas pasibaigė, todėl konteineris pereina į Exited. Tai ne klaida. Ubuntu nėra paslauga kaip nginx, kuris veikia nuolat.***

## 8 uzduotis 

```
docker pull alpine:3.20
docker pull alpine:3.21
docker pull alpine:latest
docker images alpine
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
alpine:3.20     d9e853e87e55       12.2MB         3.71MB        
alpine:3.21     bc21487101ae       12.2MB         3.71MB        
alpine:latest   deacde40308b       13.1MB         3.97MB     
docker run --rm alpine:3.20 cat /etc/os-release
docker ps -a
docker image
docker imagea
docker images
docker ps -a
docker run --rm ubuntu:latest cat /etc/os-release
docker ps -a
docker run --rm ubuntu:latest cat /etc/os-release
docker ps -a
docker run alpine:3.20 cat /etc/os-release
docker ps -a
docker rm thirsty_rhodes 
docker ps -a
docker rm sharp_herschel 
docker ps -a
docker run --rm alpine:3.20 cat /etc/os-release
docker run --rm alpine:3.21 cat /etc/os-release
docker run --rm alpine:latest cat /etc/os-release
docker images
docker tag alpine:3.20 myalpine:v1
docker images
docker tag alpine:3.21 megstamiausias
docker images
docker tag alpine:3.21 megstamiausias:alpine
docker images
docker rmi alpine:3.21 megstamiausias:alpine
docker images
docker rmi  alpine:3.21 megstamiausias
docker images
docker rmi alpine:3.20 myalpine:v1
docker images
  ```
| IMAGE | ID | DISK USAGE | CONTENT SIZE | EXTRA |
|---|---|---|---|---|
| alpine:3.20 | d9e853e87e55 | 12.2MB | 3.71MB | |
| alpine:3.21 | bc21487101ae | 12.2MB | 3.71MB | |
| alpine:latest | deacde40308b | 13.1MB | 3.97MB | |
| megstamiausias:latest | bc21487101ae | 12.2MB | 3.71MB | |
| myalpine:v1 | d9e853e87e55 | 12.2MB | 3.71MB | |
| nginx:alpine | 25a0ee122bb0 | 103MB | 29.7MB | |
| nginx:latest | d7651a0bea49 | 244MB | 66.9MB | U |
| ubuntu:latest | a8417def3fc3 | 163MB | 45.9MB | |


## 9 uzduotis

```
docker run -it --name fs ubuntu

docker image
docker images
docker run -it --name fs ubuntu
docker diff fs  
docker ps -a
docker stop fs
docker start fs
docker diff fs  
docker rm fs
docker stop fs
docker rm fs
docker ps -a
docker run -it --name fs1 ubuntu
docker ps -a
docker diff
docker diff fs1
touch notes.txt
echo "is hosto" > notes.txt 
cat notes.txt 

docker ps -a
docker start fs1
docker ps -a
docker cp --help
docker stop fs1
cd ..
cd 05
ls
cd code
ls
echo "is hosto" > host.txt
ls
cd ..
cd 04
docker cp notes.txt fs1:/root/notes.txt
docker exec fs1 cat /root/notes.txt
docker start fs1
docker exec fs1 cat /root/notes.txt
docker cp fs1:/root/notes.txt back.txt
ls
cat back.txt 
docker rm 0f fs1
docker rm -f fs1
```

## 10 uzduotis 

```
docker logs -t 
docker logs -t --tail 5
docker logs --tail 5
docker logs nginx01 --tail 5
docker logs nginx01 --since 1m
docker logs nginx01 --since 1h
docker logs nginx01 --since 1d
docker logs nginx01 --since 24h
docker logs nginx01 --since 24h --tail 5
docker logs nginx01 --since 24h --tail 10
docker ps -a --filter status=exited
docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"
docker rename nginx01 nginx_01
docker system df 
docker container prune 
docker system df 
docker image prune -a
docker system df 
history 40
history | cut -c8-
  ```
