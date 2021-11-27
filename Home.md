Welcome to the plantuml-debian wiki!

Package creation build instructions.

```
curl -L https://github.com/plantuml/plantuml/archive/v1.2020.11.tar.gz -o file.tar.tgz
cd plantuml && rm -rf skin src stdlib tools pom.xml license.txt build.xml README.md COPYING
tar -xvf ../file.tar.tgz  --strip 1
git status
git add .
git status
git commit -m " Import v1.2020.11\n\nImporting version from https://github.com/plantuml/plantuml/archive/v1.2020.11.tar.gz"
```

```
open debian/changelog
git add debian/changelog
git commit -m "increase debian build version"
git push
```