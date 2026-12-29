# 6 paskaita

## Advanced linux usage + scripting

### Demo part:

```
alias ll=ls -la
alias hs="history | cut -c8-"
sudo apt  install tree
tree -L 2
tree -L 3
tree -L 4
fsck /dev/sda
fsck /dev/sdb
fsck /dev/sdc
wc 01/README.md 
wc 01/excersise1.md 
echo Labas > output
car output
cat output
echo labasrytas >> output
cat output
find . ex
find . -type .md
find . -type md
find . -type d
find . -type f
hs
var
var ls
zsh
sudo apt install zsh
echo $shell
echo $SHELL
TEST=labastestas
echo $TEST
export TEST=labastestas
echo $TEST
find ~ -iname '*read*'|sort >rastifailai.txt
chmod +x myscript.sh
touch myscript.sh
ls
chmod +x myscript.sh
nano myscript.sh 
./myscript.sh 
nano myscript.sh

grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' datos.txt > rastos_datos.txt

touch people.txt
nano people.txt
awk -F', *' '{print $1 " - " $3}' people.txt > names_and_countries.txt
cat names_and_countries.txt
```

