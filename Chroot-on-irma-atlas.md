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

# I want X11

## First option
If you want to check you results, it is highly recommended to copy them locally to process them :
```bash
rsync -urv username@irma-atlas:/where/i/store/my/files /where/i/want/them
```
Consider the rsync as the default tool, do not switch to sshfs.

## Second option
If you have to check your results from irma-atlas (on the host, not from the chrooted env), you can use 
````
ssh -Y
```
to export the display.

## Third option
That is if you really need to launch specific X11 apps.
On the host system, connected via ssh with the -Y option
```
echo $DISPLAY
xhost +local
```
and once you've entered the chrooted env:
```
export DISPLAY=`what the echo tells you`
```

# Used script on irma-atlas to set up a chroot
```bash
arch=amd64
version=stable
base=chroots
MY_CHROOT=/$base/$version/$arch
mkdir -p $MY_CHROOT
chgrp chroot $MY_CHROOT

# Instal base system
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