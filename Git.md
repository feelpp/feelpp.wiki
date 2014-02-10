# Comment récupérer un dépôt GIT sans `git clone`

On appelle A le serveur d'accès ou la machine local et B le serveur de calcul.

## Tunnel SSH

Sur A (avec xxx entre 10 000 et 65 535):
```
ssh -R xxx:github.com:9418 <Your Login>@supermuc.lrz.de
```
Sur B:
```
git clone git://localhost:xxx/git/git
```

## SSHFS

On monte en sshfs le $HOME de B sur A.

Sur A:
```
sshfs -o workaround=rename <Your Login>@supermuc.lrz.de: <Mount Point>
cd <Mount Point>; git clone ...
```
Maintenant, sur B, on trouve dans le $HOME le clone désiré.

On peut donc modifier le code depuis B et faire des push/pull depuis A.

L'idée finale est de faire le clone via un tunnel ssh puis les push/pull en NFS.

## Git Bare

Si un serveur de calcul ne permet pas la récupération d'un répertoire git (avec git clone),
une solution consiste à créer un répertoire intermédiaire dit bare.

Assurez-vous que git soit disponible sur B. Pour Supermuc, rajoutez `module load git` dans le `$HOME/.bashrc`

### Initialisation

On commence par créer le répertoire bare sur B :
```
mkdir github-bare; cd github-bare
git --bare init feelpp
```
sur la machine A, on récupère le répertoire git standard et on ajoute le répertoire bare de la machine B comme remote en lui donnant un nom (ex myname) :
```html
git clone https://github.com/feelpp/feelpp.git
cd feelpp
git remote add <myname> ssh://<login>@<addresseDeB>/home/.../github-bare/feelpp
```
Si un port (ex 32023)  est nécessaire pour l'accès à la machine B, on a alors :
```html
git remote add <myname> ssh://<login>@<addresseDeB>:32023/home/.../github-bare/feelpp
```
Toujours sur A, on met à jour le répertoire bare de la machine B (par exemple pour la branche develop) :
```
git push <myname> develop
```
Ensuite sur B, on met la branche develop comme HEAD :
```
cd github-bare/feelpp/
git symbolic-ref HEAD refs/heads/develop
```
Puis, on peut finalement récupérer le répertoire git standard avec :
```
cd; mkdir github; cd github
git clone /home/.../github-bare/feelpp/
```
### Faire un pull sur la machine B
sur A :
```
git pull
git push <myname> develop
```
sur B :
```
cd github/feelpp
git pull
```

### Faire un push sur la machine B :
sur B :
```
git commit ....
git push
```
sur A :
```
git pull <myname> develop
git push origin develop
```

### Récupérer une autre branche que develop sur la machine B :
Mettons que l'on souhaite récupérer la branche MaBranche. Il faut toujours commencer par récupérer la branche develop. Attention il faut bien avoir fait sur la machine B :
```
git symbolic-ref HEAD refs/heads/develop
```
Une fois qu'on a récupéré la branche develop alors sur la machine A on envoie la branche MaBranche via
```
git push <myname> MaBranche
```
Puis on la récupère sur B :
```
cd github/feelpp
git pull
git checkout MaBranche
```