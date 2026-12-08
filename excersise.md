# commands 

change directory `cd`

generate ssh keys: 
`ssh-keygen -t ecdsa`

list files:
`ls`

initialize and push code to new repo: 
```bash
echo "# DevOpsUA7" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin evaldas.marciunas@bttcloud.com:emarciunas/DevOpsUA7.git
git push -u origin main
```

Push code after changes:

Save changes to the file.

Run:
```bash
git commit -m "Some message"
git push
```
