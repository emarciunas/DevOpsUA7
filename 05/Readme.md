# Homework Assignment

1. Create a container with a bind mount to a directory in your WSL home
   (not under /mnt/c) and store data from the container there. Explain the
   purpose of bind mounts and when they are useful.
```
docker run -dit --name bm -v ~/DevOpsUA7/05/extdata:/data alpine
ls
docker ps
docker exec bm ls /data
docker exec bm cat /data/failas.txt
nano failas.txt 
sudo su
docker exec bm ls /data
docker exec bm cat /data/failas.txt
```
*Paskirtis ir kada naudinga. Bind mount prijungia konkretų hosto katalogą ar failą prie konteinerio, todėl abi pusės mato tuos pačius failus realiu laiku. Naudinga:
kūrimo metu: kodą redaguoji hoste, o vykdai konteineryje, be image perkūrimo;
konfigūracijos failams perduoti konteineriui;
duomenims ar logams iš konteinerio gauti tiesiai hoste;
kai reikia aiškiai žinoti, kur duomenys fiziškai guli.*


2. Set up two containers on a custom (user-defined) Docker network: one runs
   a web server, the other fetches a page from it by container name with curl
   or wget. Document the steps and commands.
```
docker network create mynet
docker network ls
docker network inspect mynet
docker run -d --name web --network mynet nginx
docker run --rm --network mynet alpine wget -qO- http://web
docker run --rm --network mynet curlimages/curl -s http://web
```
3. Run a simple web application with a published port. Test it from WSL and
   from Windows, and check the mapping with docker port. Explain why
   published ports need care (they bypass the host firewall).

```
docker run --name site -p 8080:80 nginx
docker ps -a
docker start site
docker ps -a
curl http://localhost:8080
docker port site
docker rm -f site
```


4. Create a container that prints a custom message from an environment
   variable (for example docker run -e MESSAGE=Hi alpine sh -c 'echo
   $MESSAGE'). Show that the message changes when you pass a different
   value, and explain the benefits of environment variables.

```
docker run -d --name var -e text=kintamasis alpine sleep infinity
docker exec var sh -c 'echo $text
export text=kintamasis
echo $text
docker run --rm -e text alpine sh -c 'echo $text'
```
*ta pati image naudojama skirtingose aplinkose (dev, test, prod) be perkūrimo;
konfigūracija atskirta nuo kodo;
paprasta perduoti nustatymus (pvz. MYSQL_ROOT_PASSWORD, LOG_LEVEL);
galima įkelti iš failo (--env-file) ir nustatyti numatytąsias reikšmes Dockerfile (ENV), kurias galima perrašyti paleidžiant.*

5. "Data that survives the container": Create a named volume with docker volume create my_db_volume and start MySQL on it: docker run -d --name db1 -v my_db_volume:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=pass mysql. Wait until docker logs db1 shows "ready for connections", then create a database with docker exec -it db1 mysql -uroot -ppass -e "CREATE DATABASE school;". Remove the container with docker rm -f db1, start a new container db2 on the same volume, and show that SHOW DATABASES; still lists school. Find where the data is stored with docker volume inspect my_db_volume, and explain what would happen without the volume.

```
docker volume create my_db_volume
docker run -d --name db1 -v my_db_volume:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=vilnius mysql
docker exec -it db1 mysql -uroot -pvilnius -e "CREATE DATABASE school;"
docker exec -it db1 mysql -uroot -pvilnius -e "SHOW DATABASES;"
docker volume ls
docker rm -f db1
docker run -d --name db2 -v my_db_volume:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=vilnius mysql
docker logs db2
ocker exec -it db2 mysql -uroot -pvilnius -e "SHOW DATABASES;"
docker exec -it db2 mysql -uroot -ppass -e "SHOW DATABASES;"
docker volume inspect my_db_volume
docker rm -f db2
docker volume rm my_db_volume
```
*Jei paleistumėme docker run -d --name db1 -e MYSQL_ROOT_PASSWORD=pass mysql be -v, MySQL image deklaruoja VOLUME /var/lib/mysql, todėl Docker sukurtų anoniminį volume su atsitiktiniu vardu. Jį sunku atpažinti, jis neprijungiamas automatiškai prie naujo konteinerio, todėl docker rm -fv db1 (su -v) jį ištrintų kartu su konteineriu. Rezultatas: naujas konteineris db2 pradėtų su tuščia duomenų baze ir school neliktų. Kitaip tariant, duomenys priklausytų konteinerio gyvavimo ciklui, o ne nepriklausomai egzistuotų.*

6. "Sharing a volume and read-only mounts": Run a writer container with docker run -d --name writer -v shared_logs:/logs alpine sh -c 'while true; do date >> /logs/time.log; sleep 5; done'. Run a reader on the same volume mounted read-only: docker run -d --name reader -v shared_logs:/logs:ro alpine sleep 1000. Show with docker exec reader tail /logs/time.log that the reader sees new lines, and that docker exec reader touch /logs/test fails with "Read-only file system". Explain when a read-only mount is useful, for example for configuration files.

```
docker run -d --name writer -v shared_logs:/logs alpine sh -c 'while true; do date >> /logs/time.log; sleep 5; done'
docker run -d --name reader -v shared_logs:/logs:ro alpine sleep 1000
ls
docker exec reader tail /logs/time.log
docker exec reader touch /logs/test
docker exec reader tail /logs/time.log
docker volume ls
```
*Mažinamas žalos plotas, least privledge teises*

7. "Mount types side by side": Start one container with all three mount types: docker run -d --name mounts -v my_volume:/vol -v ~/bind_dir:/bind --tmpfs /cache nginx. Create a file in each of /vol, /bind and /cache. Then stop and start the container, and check which files are still there. Use docker inspect -f '{{json .Mounts}}' mounts to show the type and source of each mount (tmpfs does not appear there; check HostConfig.Tmpfs instead). Finally, run the same named volume with the explicit --mount type=volume,source=my_volume,target=/vol syntax, and write down when you would choose each mount type.
```
docker run -d --name mounts -v my_volume:/vol -v ~/bind_dir:/bind --tmpfs /cache nginx
docker volume ls
docker volume rm shared_logs 
docker volume ls -f
docker volume ls f
docker ps -a
docker rm reader -f
docker rm writer -f
docker volume rm shared_logs 
ls
ls ~/bind_dir
cd ~/bind_dir
ls
cd ~/DevOpsUA7/05/extdata
docker exec mounts sh -c 'echo vol > /vol/f.txt; echo bind > /bind/f.txt; echo cache > /cache/f.txt'
docker exec mounts sh -c 'ls /vol /bind /cache'
docker stop mounts
docker start mounts
docker exec mounts sh -c 'ls /vol /bind /cache'
docker mounts
docker mounts ls
docker inspect -f '{{json .Mounts}}'
docker inspect -f '{{json .Mounts}}' mounts
docker inspect -f '{{json .HostConfig.Tmpfs}}' mounts
docker run -d --name mounts2 --mount type=volume,source=my_volume,target=/vol nginx
docker exec mounts2 cat /vol/f.txt
docker rm -f mounts mounts2
docker volume rm my_volume
docker volume ls
docker volume
```
*Kada kurį tipą rinktis*
- *Named volume	Duomenys, kurie turi išlikti ir kuriuos valdo Docker: duomenų bazės, bendri duomenys tarp konteinerių. Lengva daryti atsargines kopijas ir perkelti*
- *Bind mount	Kūrimas (kodas redaguojamas hoste), konfigūracijos failai, duomenys, kuriuos norite matyti ar keisti hoste. Priklauso nuo hosto katalogų struktūros.*
- tmpfs	Laikini ir jautrūs duomenys: talpykla, sesijos, laikinos paslaptys. Greita ir niekada neįrašoma į diską, bet dingsta sustabdžius konteinerį.


8. "Default bridge vs user-defined network": Start two containers on the default bridge (docker run -d --name a1 nginx and docker run -d --name a2 nginx). Show that docker exec a1 curl -s a2 fails, but curl to a2's IP address (from docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' a2) works. Then create two networks with your own subnets (--subnet 172.31.2.0/24 and 172.31.3.0/24), put one nginx container on each, and show that they cannot reach each other. Connect one container to the second network with docker network connect, show that it now works, disconnect it again, and list each network's containers with docker network inspect.

```
docker run -d --name a1 nginx
docker run -d --name a2 nginx
docker exec a1 curl -s --max-time 3 a2
echo "exit code: $?"
A2_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' a2)
echo $A2_IP
docker exec a1 curl -s --max-time 3 $A2_IP | head -5
docker network create --subnet 172.31.2.0/24 net1
docker network create --subnet 172.31.3.0/24 net2
docker run -d --name c1 --network net1 nginx
docker run -d --name c2 --network net2 nginx
C2_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' c2)
docker exec c1 curl -s --max-time 3 $C2_IP
echo "exit code: $?"
docker exec c1 curl -s --max-time 3 c2
echo "exit code: $?"
docker network connect net2 c1
docker exec c1 curl -s --max-time 3 c2 | head -5
docker network disconnect net2 c1
docker exec c1 curl -s --max-time 3 c2
echo "exit code: $?"
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' net1
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' net2
docker network inspect -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}' bridge
docker rm -f a1 a2 c1 c2
docker network rm net1 net2
```

9. "Network drivers and port binding": Run docker run --rm --network none alpine ip a and show that only the loopback interface exists, then show that ping -c 1 1.1.1.1 fails from such a container. Run nginx with --network host (Docker Engine in WSL, or turn on host networking in Docker Desktop) and show that curl http://localhost works without -p. Then publish nginx twice, once with -p 8888:80 and once with -p 127.0.0.1:8889:80. Test both from WSL and from Windows, and explain why only one of them can be reached from Windows.

```
docker run --rm --network none alpine ip a
docker run --rm --network none alpine ping -c 1 1.1.1.1
docker run -d --name hostnginx --network host nginx
curl -s http://localhost | head -5
docker run -d --name pub_all -p 8888:80 nginx
docker run -d --name pub_local -p 127.0.0.1:8889:80 nginx
docker ps --format 'table {{.Names}}\t{{.Ports}}'
curl -s --max-time 3 http://localhost:8888 | head -3
curl -s --max-time 3 http://localhost:8889 | head -3
hostname -I
curl.exe --max-time 3 http://localhost:8888
curl.exe --max-time 3 http://localhost:8889
curl.exe --max-time 3 http://172.23.132.205:8888
curl.exe --max-time 3 http://172.23.132.205:8889
```
- *-p 8888:80 publikuoja portą visuose hosto adresuose (0.0.0.0), todėl jį galima pasiekti iš bet kurio tinklo sąsajos, įskaitant iš Windows ir kitų kompiuterių.*
 - *-p 127.0.0.1:8889:80 susieja portą tik su loopback adresu (127.0.0.1), todėl jis pasiekiamas tik iš paties hosto (čia WSL). Iš Windows ar tinklo per kitą adresą prie jo prieiti negalima.*


10. "Env files, Dockerfile defaults and secrets": Create app.env with three variables (APP_NAME, LOG_LEVEL, GREETING) and pass it with docker run --rm --env-file app.env alpine env. Write a Dockerfile FROM alpine, with ARG BUILD_VERSION=1.0, ENV GREETING="Hello" LOG_LEVEL=info and CMD echo "$GREETING, log level: $LOG_LEVEL". Build it with docker build --build-arg BUILD_VERSION=2.0 -t env_demo ., run it once with the defaults and once with -e GREETING=Labas, and show that BUILD_VERSION is not in the container's environment. Finally, run a container with -e DB_PASSWORD=secret123 and find the password in docker inspect. Explain why secrets should not be passed this way.

```
mkdir -p ~/DevOpsUA7/05/envdemo && cd ~/DevOpsUA7/05/envdemo
cat > app.env <<'EOF'
APP_NAME=demo
LOG_LEVEL=debug
GREETING=Sveiki
EOF
docker run --rm --env-file app.env alpine env
cat > Dockerfile <<'EOF'
FROM alpine
ARG BUILD_VERSION=1.0
ENV GREETING="Hello" LOG_LEVEL=info
CMD echo "$GREETING, log level: $LOG_LEVEL"
EOF
docker build --build-arg BUILD_VERSION=2.0 -t env_demo .
docker run --rm env_demo
docker run --rm -e GREETING=Labas env_demo
docker run --rm env_demo env | grep -E 'BUILD_VERSION|GREETING|LOG_LEVEL'
docker run -d --name secret_demo -e DB_PASSWORD=secret123 alpine sleep 300
docker inspect -f '{{.Config.Env}}' secret_demo
docker inspect secret_demo | grep DB_PASSWORD
docker rm -f secret_demo
docker rmi env_demo
```
- *Kiekvienas, kuris gali naudoti Docker (docker inspect, docker exec), mato slaptažodį aiškiu tekstu.*
- *Jis lieka komandų istorijoje (history) ir gali patekti į skriptus, .env failus ir versijų kontrolę (git).*
- *Kintamieji paveldimi vaikinių procesų, todėl gali nutekėti į logus, klaidų ataskaitas ar diagnostiką.*
- *Įrašytas per ENV ar ARG Dockerfile slaptažodis lieka image sluoksniuose (docker history), taigi kas gauna image, gauna ir slaptažodį.*


![alt text](image.png)