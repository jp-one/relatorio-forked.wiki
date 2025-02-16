Welcome to the relatorio-forked wiki!

Forked from https://foss.heptapod.net/tryton/relatorio

```bash
cd
git clone git://repo.or.cz/fast-export.git
sudo apt install mercurial

hg clone https://foss.heptapod.net/tryton/relatorio hg_relatorio

git init git_repo
cd git_repo
~/fast-export/hg-fast-export.sh -r ~/hg_relatorio

git checkout HEAD
git remote add origin git@github.com:jp-one/relatorio-forked.git
git fetch
git merge origin/master
git status

git push origin master
```