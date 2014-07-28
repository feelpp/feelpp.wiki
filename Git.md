## How to access a git repository without ssh or http(s) access

This tutorial will guide you through the steps of cloning a git repository, when there is a firewall restraining access to internet, notably the case on supercomputers. In this case, you won't be able to clone a git repository through https or ssh.

Let A, be a computer that has access to B and the internet, and B be the firewalled server, where you want to clone your repository.

### Git Bare

When a computer cannot access the internet (and thus is not be able to use `git clone`), you can use a bare repository.    
When you use git, traditionally you would do a `git clone`, that will create a local copy of a repository. This local copy consists in a .git directory (file versions, ...) and a checkout of the default branch. A bare repository is a repository that only contains the .git directory.

First ensure that git is available on B. Typically, if it is a cluster frontal server, you can load modules, e.g `module load git`. You can add this to your default module configuration, be wary though as if you add this `module load` to your `$HOME/.bashrc`, you might end up with strange behaviours, notably with `scp`.

#### Initialization

First, create and initialize the bare repository on B:
```
(B) cd; mkdir -p git/feelpp-bare; cd git/feelpp-bare
(B) git --bare init
```

On A, we first get a clone of Feel++:
```html
(A) cd; mkdir git; cd git
(A) git clone https://github.com/feelpp/feelpp.git
(A) cd feelpp
```
Then we add B as a remote repository for A (this will allow us to push/pull data from/to it). Let's name it fwserver:
```html
(A) git remote add fwserver ssh://<login>@<B>/home/.../git/feelpp-bare
```
If a port (e.g 32023) needs to be specified for remote access, you can use the following command:
```html
(A) git remote add fwserver ssh://<login>@<B>:32023/home/.../git/feelpp-bare
```

From A, you can then push a branch on B using the remote host that ou just created (e.g the develop branch):
```
(A) git push fwserver develop
```

<!-- Should not be necessary
Ensuite sur B, on met la branche develop comme HEAD :
```
cd github-bare/feelpp/
git symbolic-ref HEAD refs/heads/develop
```
-->

Then, on B, you can pull the branch from the bare repository with:
```
(B) cd; cd git
(B) git clone /home/.../git/feelpp-bare
```

#### Update the files on B (Pull from B)
On A: first, update the files, then push the changes to B bare repository :
```
(A) git pull
(A) git push fwserver develop
```
On B, checkout the changes from the bare repository:
```
(B) cd; cd git/feelpp
(B) git pull
```

#### Push changes from B:
On B, first commit your changes and push them to the bare repository (still on B) :
```
(B) git commit ....
(B) git push
```
On A, Get the changes from B bare repository on A:
```
(A) git pull fwserver develop
```
On A: push the changes to the origin:
```
(A) git push origin develop
```

#### Get a new branch on B:
Let's say that you want to pull the branch named mybranch on B.
<!-- Is not necessary normally
Il faut toujours commencer par récupérer la branche develop. 
Attention il faut bien avoir fait sur la machine B :
```
git symbolic-ref HEAD refs/heads/develop
```
Une fois qu'on a récupéré la branche develop alors sur la machine A on envoie la branche MaBranche via
-->
On A, you push the branch on the bare repository of B:
```
(A) git push fwserver mybranch
```
On B, you pull the changes from the bare repository, then checkout the new branch:
```
(B) cd; cd git/feelpp
(B) git pull
(B) git checkout mybranch
```

### SSH Tunnel

This solution uses an ssh tunnel to create an access to github and be able to clone the repository.
On A, with xxx, a port number not already in use (the range [10 000, 65 535] should be safe):
```
ssh -R xxx:github.com:9418 <your Login>@B
```
On B:
```
git clone git://localhost:xxx/git/git
```

### SSHFS

Here we mount the $HOME directory of B on A using sshfs.

On A:
```
sshfs -o workaround=rename <your Login>@B: <Mount Point>
cd <Mount Point>; git clone ...
```

Now, on B, we find in the $HOME directory the clone of the repository.   
You can thus modify the code from B and use push/pull from A.   
The main idea here is to clone via the ssh tunnel and do the push/pull with SSHFS.