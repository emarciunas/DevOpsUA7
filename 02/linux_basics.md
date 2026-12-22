```
cd 02
ls
touch linux_basics.txt
nano linux_basics.txt
ls --help | grep -i size
nano linux_basics.txt
cp --help | grep -i interactive
nano linux_basics.txt
nano linux_basics.txt
type cd
nano linux_basics.txt
pwd
nano linux_basics.txt
cd /var/log
pwd
cd ~/homework/
pwd
cd /var/log
pwd
cd -
pwd
cd ..
cd //
cd ..
cd ..
cd ..
ls
cd etc
pwd
cd -
cd ~
ls
pwd
cd ..
cd ..
ls
cd etc
pwd
cd ~/homework/
mkdir "My notes"
ls
cd 'my notes'
cd "my notes"
cd "My Notes"
ls
cd 'My notes'
pwd
cd ..
cd My\notes
cd My\ notes
pwd
touch report{1,2,3}.txt data.csv notes.md
ls -1 *.txt
ls -1 report?.txt
echo rm report[12].txt
rm report[12].txt
ls -la
wc -l /etc/passwd
less /etc/passwd
cut -d: -f1 /etc/passwd | sort
cut -d: -f7 /etc/passwd | sort | uniq -c
ls
ls /nonexistent
echo $?
ls -la
echo $?
ls
nano linux_basics.txt
mkdir archive
rmdir archive/
mkdir archive && cp file2.txt archive
ls
ls ar
ls archive/
nano linux_basics.txt
test -f nofile.txt || echo missing
test -f file1.txt || echo missing
apt update
sudo apt update
clear
du -sh -d 3 /usr | sort -h
du -sh 3 /usr | sort -h
du -sh /usr/* 3
du -sh /usr/* 3 | sort -h
du -sh /usr/* | sort -h | tail -n 3
file /bin/ls /etc/passwd archive_test.tar
ls
cd archive/
ls
cd ..
tar -cf archive_test.tar file1.txt
ls
file /bin/ls /etc/passwd archive_test.tar
stat file1.txt
nano file1.txt
stat file1.txt
sleep 600 &
sleep 600 &
jobs
fg %1
bg %1
bg %2
sleep 600
sleep 600 &
fg %3
bg %3
jobs
ps
kill 16849
ps
kill -16912
kill -16912
kill 16912
ps
```