This page is now deprecated (See. the new page)

If you have access to irma-atlas and belongs to the local group "chroot", that wiki is for you.

# What is irma-atlas

Irma-atlas is a computer used by students, professors, engineers and researchers at irma.

The server specifications are the following:
- 64 cores on 4 sockets (AMD Opteron 6386 SE 2.8 Ghz),
- 1/2 To of RAM,
- 2.4 To of storage on SSD, (directory: /ssd)
- 70 To for data storage (10'000 rpm HDD), (directory: /data)
- NFS mount for access to laboratory data, (such as /home)
- 2 PCI-Express 16x ports et 3 PCI-Express 8x ports.

This server is designed to answer opposite needs: it has to be stable, that mean the server has to be installed with a stable distribution to accept management software. It has to easily propose the latest gcc, clang and other petsc releases.

The answer is: chroot.

# What is a "chroot"

"to chroot" is "to change the /".
That is if you install a complete system on a directory and you "chroot" that directory, you will only see the "chrooted environment": you will be jailed in it.
It could be useful to run 32 bits applications in a 64 bits system, or - in our case - to have access to "debian unstable" on a "debian stable" system.

# How does it work

Once you are connected to the host, you have to list the different available chroot:
```bash
schroot -l
```
and choose one:
```bash
schroot -c "a name"
```

On irma-atlas, you should see at the beginning of the prompt the name of your chroot. If not, it is recommended to modify your prompt to display 
````
/etc/debian_chroot
```

Here, you have access to your $HOME and other directories, such as /data /tmp /ssd.

Please take note:
**Who writes in a directory inside a chroot writes in it outside**
That is we have mounted some directories inside the chroot: it could be very convenient for you. You do not have to be in the chrooted env to edit your files (code, config, geo, log, res...)

For the moment, you have three different chroot: debian stable(_amd64)/testing(_amd64)/unstable(_amd64).

Please take note:
***The one who compile something inside a chroot has no reason to be able to make it run outside.*** 
That is if you compile something in the chroot `unstable` and day and want one other to make it run, you have to re-enter that chroot.
# Directories

If you are registered as a NIS user, you have access to your $HOME as on irma-hpc2 (for example) on 
```
/home/u*/`whoami`
```
If you are registered as a local user, you're home directory is local and in that directory:
```
/home/atlas_home/`whoami`
```
The filesystem is the following:
```

rootfs                             129G   13G  110G  11% /
udev                                10M     0   10M   0% /dev
tmpfs                               51G  732K   51G   1% /run
/dev/mapper/irma--atlas-root       129G   13G  110G  11% /
tmpfs                              5,0M     0  5,0M   0% /run/lock
tmpfs                              101G   72K  101G   1% /run/shm
/dev/sda1                          228M   20M  197M  10% /boot
/dev/mapper/irma--atlas--ssd-ssd   2,2T   19G  2,1T   1% /ssd
/dev/mapper/irma--data-data         55T   14G   52T   1% /data
xxx.xxx.xxx.xxx:/home/u1               2,0T  997G  917G  53% /home/u1
xxx.xxx.xxx.xxx:/home/u2              1008G  409G  549G  43% /home/u2
xxx.xxx.xxx.xxx:/home/u3              1008G  352G  606G  37% /home/u3
```
It is recommended to use /ssd to compile and run and /data to store your informations.
Be careful, /data is not backuped!
It has a raid filesystem.

# Connect to Atlas

## From the University
`ssh <user>@irma-atlas`
## From the outside
You have to provide us your ip adresse to let you come in.
`ssh <user>@irma-atlas.u-strasbg.fr `
### Through a VPN
If you have set up a VPN - that is you have multiple interfaces on your system - you have to specify the one which has the ip you have given, that is:
`ssh -b <your.ip.adress> <user>@irma-atlas.u-strasbg.fr`

# I want X11

## First option
If you want to check you results, it is highly recommended to copy them locally to process them :
```bash
rsync -urv username@irma-atlas:/where/i/store/my/files /where/i/want/them
```
Consider the rsync as the default tool, do not switch to sshfs.

## Second option - Not in chroot
If you have to check your results from irma-atlas (on the host, not from the chrooted env), you can use 
````
ssh -Y
```
to export the display.

## Third option
That is if you really need to launch specific X11 apps.
On the host system, connected via ssh with the -Y option
```
ssh -Y user@irma-atlas.u-strasbg.fr
echo $DISPLAY
```
and once you've entered the chrooted env:
```
schroot -c unstable
export DISPLAY=`what the echo tells you`
```

# Script used on irma-atlas to set up a chroot - ADMIN ONLY
```bash
arch=amd64
version=stable
base=chroots
MY_CHROOT=/$base/$version/$arch
mkdir -p $MY_CHROOT
chgrp chroot $MY_CHROOT

# Install base system
cd /$base/$version
debootstrap --arch $arch $version $MY_CHROOT http://http.debian.net/debian/

#Create the sourced files at startup
cp -rf /etc/schroot/unstable_amd64 /etc/schroot/$version"_"$arch
#Create the schroot conf file
cp /etc/schroot/schroot.conf /etc/schroot/schroot.conf.orig
echo "" >> /etc/schroot/schroot.conf
echo "[$version"_"$arch]" >> /etc/schroot/schroot.conf
echo "type=directory" >> /etc/schroot/schroot.conf #To allow script at chroot startup
echo "directory=$MY_CHROOT" >> /etc/schroot/schroot.conf
echo "groups=chroot" >> /etc/schroot/schroot.conf #Only users belonging to group "chroot" are allowed to acces that chroot
echo "root-groups=" >> /etc/schroot/schroot.conf #No one is allowed to access schroot without password. (add chroot groups here to allow it)
echo "profile=$version"_"$arch" >> /etc/schroot/schroot.conf #files in /etc/schroot/$version_$base will be sourced at startup
echo "personality=linux" >> /etc/schroot/schroot.conf
```

Change the timezone if not correctly set: (in the chroot)   
`sudo dpkg-reconfigure tzdata`

# Prompt displaying the chroot if so

## bash
Even if then script is defined on irma-atlas, you may be interested in using it elsewhere - if you have overwritten it by example.
```
# set variable identifying the chroot you work in (used in the prompt below)
if [ -z "${debian_chroot:-}" ] && [ -r /etc/debian_chroot ]; then
    debian_chroot=$(cat /etc/debian_chroot)
    # set a fancy prompt (non-color, overwrite the one in /etc/profile)
    PS1='${debian_chroot:+($debian_chroot) - }\u@\h:\w\$ '
fi
```
## zsh
You may define your PS1 environment variable like that - considering you have defined the others used variables:
```
# set variable identifying the chroot you work in (used in the prompt below)
if [[ -a "/etc/debian_chroot" ]]; then
  cn="%{$fg[$date_colori]%}$(cat /etc/debian_chroot)"
  PS1="[$cn] * $root_color$user$end$root_color@$host$end$root_color:$cpath$end%# %b%u"
else
  PS1="$root_color$user$end$root_color@$host$end$root_color:$cpath$end%# %b%u"
fi
```

#Changing mpi implementation.

That section is for memory, please do not try it.
```
update-alternatives --list mpi
update-alternatives --set mpi /usr/include/mpich
update-alternatives --list mpirun
update-alternatives --set mpirun /usr/include/mpich
```

#Run a program in the background

### Nohup
One way is to send the scripts out of the ssh session using this command
```
ssh user@host "nohup script1 > /dev/null 2>&1 &; nohup script2; ..."
```

Note: Be careful, you can't use nohup in your ssh session. Why ?
When you exit your ssh session, a SIGTERM signal is sent which will close all
process with the user UID (Even background ones).

### Screen (recommended)
Screen is a windows manager that let you create virtual terminals in several process.
(See the [Manual](http://www.gnu.org/software/screen/manual/screen.html) for full details)

- Run a program in the background:
```Shell
screen     # open shell in a virtual window (BEFORE using chroot!)
screen -d  # detach your virtual terminal
```
You can now exit from your ssh session.

- To recover your virtual terminal, use
```Shell
screen -r
```
- To list all available windows, type
```Shell
screen -ls
```
There are many shortcuts you can use. Some of them are sumed up here:
- `<ctrl+a>` `<?>` Displays commands infos
- `<ctrl+a>` `<:>` Enter to the command prompt of screen
- `<ctrl+a>` `<">` Window list
- `<ctrl+a>` `<0>` opens window 0
- `<ctrl+a>` `<c>` Create a new window
- `<ctrl+a>` `<S>` Split current region into two regions
- `<ctrl+a>` `<tab>` Switch the input focus to the next region
- `<ctrl+a>` `<ctrl+a>` Toggle between current and previous region
- `<ctrl+a>` `<Esc>` Enter copy Mode
- `ctrl+a>` `<Q>` Close all regions but the current one
- `<ctrl+a>` `<X>` Close the current region
- `<ctrl+a>` `<d>` Detach from the current screen session

If you want to make you screen more user-friendly, you can customize it so that the bottom status line displays all the terminals opened in screen and the currently opened one. There are some configuration examples in the following link: [.screenrc examples](https://bbs.archlinux.org/viewtopic.php?id=55618)

See [Manual](http://www.gnu.org/software/screen/manual/screen.html) for other features.