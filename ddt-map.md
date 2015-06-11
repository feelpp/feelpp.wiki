# DDT/MAP

## General description
DDT and MAP are tools that help debugging and profiling multi-threaded and multi-processes applications. The licence provides service for up to 8 processes or 8 users.

The licence server is automatically launched on irma-atlas (The licence is bound to irma-atlas). Then you can either use the tools via export display on irma-atlas or use a remote client launched on your local computer.

You can check the server occupancy on the [following web page](http://irma-atlas:4241/status.html)

The application executables are all located in `/opt/allinea/forge/bin`, and some examples and documentation are respectively located in: `/opt/allinea/forge/examples` and `/opt/allinea/forge/doc`.

## Remote connection
If you want to use DDT or MAP remotely, you first have to install the [remote client application](http://www.allinea.com/products/downloads) on your local computer (links are located at the bottom of the page). If the application you want to debug/profile is located in the main system (i.e. not chroots), no additional setup is required.
When you configure the "Remote Installation Directory" you have to put
```
/opt/allinea/forge
```
<!-- Previous debian installation info
If your application is located in a chroot, you have to modify the way the ***local client*** will connect to irma-atlas, so that your application is launched in the correct chroot environment. 
To do so, you have to create/modify ***on the client side*** a file named `~/.allinea/remote-exec` and use the following template file:
```
#!/bin/sh
HOSTNAME=$1
shift
ssh $HOSTNAME schroot -c <chroot> -- $*
```
Where `<chroot>` is the chroot environment in which you want to execute the application.   
You then have to make the script executable (`chmod u+x ~/.allinea/remote-exec`) for the local client to recognize it.
-->
***

**Please be patient**: It might take some time to launch the application. You can avoid having a timeout message being displayed by using the environment variables DDT_NO_TIMEOUT/MAP_NO_TIMEOUT.

To set such a variable:
- you may export them (.bashrc, .profile ...) and launching the remote client via the terminal (`open -a ...`)
- setting it as a system variable (`launchctl` with osX, depends on your system version).
 
***

**A note on modules**:
If you want to debug/profile an application built with libraries loaded with the `module` command, the same modules must be loaded when ddt or map will connect to the remote machine. Otherwise your application will try to use system libraries that might not be compatible with the modules you used.
To load thoses modules, you have to create a file named `remote-init` file, that will initialize the environment, and put it in the `~/.allinea` directory. This file has to be created on the server to which you will connect and that has `module` installed.
    
For example, if you want to load the gcc490.profile module, you would put the following commands in `~/.allinea/remote-init` on the remote server:
```
#!/bin/bash

# source module configuration
. /etc/profile.d/modules.sh

# source atlas configuration for modules
PREVPATH=`pwd`
cd /data/software/config/etc
. ./feelpprc.sh
cd ${PREVPATH}

module load gcc490.profile
```

## Note: Update from version 4.x to version 5.x

Allinea tools has been renamed Allinea forge, thus there are some changes.
The applications are no longer located in:   
```
/opt/allinea/tools
```
But in:   
```
/opt/allinea/forge
```

In the event that you are not able to connect to the server from the client, you have to modify the configuration. To do so, follow those steps:
- Launch Allinea forge client ;
- Click on the dropdown list below `Remote Launch` and click configure ;
- Edit the entry for the connection to atlas, normally named `login@irma-atlas` ;
- Change the remote installation directory from `/opt/allinea/tools` to `/opt/allinea/forge` ;
- (Optional) Check that the connection is working by clicking `Test Remote Launch`
- Finally click `Ok` and `Close` to validate the changes.

## In a nutshell
[Checking the availability:](http://irma-atlas:4241/status.html)
Applications: `/opt/allinea/tools/bin`

## ADMIN ONLY - Installation of Allinea Forge 5.0

* Download the latest version of the packages from the website:
  * The licence server package and the Forge package from [Allinea Downloads](http://www.allinea.com/products/downloads/download-allinea-ddt-and-allinea-map)
  * The performance reports package from [Allinea PR Downloads](http://www.allinea.com/products/performance-reports/download)

* Decompress and install the 3 packages as root with the `textinstall` script. The applications will be installed in /opt/allinea.

* Copy the Licence.XYZW file into /opt/allinea/licenceserver/licences
* Copy the Licence file into /opt/allinea/forge/licences
* Copy the PR Licence into /opt/allinea/reports/licences

* Install the licence service into the system: (see [Allinea support documentation](http://www.allinea.com/user-guide/licence-server/UsingTheLicenceServer.html))
  * `sudo ln -s /opt/allinea/licenceserver/bin/allinea_licensing_init /etc/init.d`
  * `update-rc.d allinea_licensing_init defaults`
  * `sudo service allinea_licensing_init start`

* If you are on an Ubuntu system and you are debugging in-place, you might encounter a problem where you cannot attach to the process to be debugged.
```
G.3.1 The system does not allow attaching to processes (Ubuntu)   
The Ubuntu ptrace scope control feature does not allow a process to attach to other processes it did not launch directly (see http://wiki.ubuntu.com/Security/Features#ptrace for details).   
To disable this feature until the next reboot run the following command:   
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope   
To disable it permanently add this line to /etc/sysctl.conf:   
kernel.yama.ptrace_scope = 0   
(this will take effect after the next reboot)
```
<!-- Previous debian installation info

Allinea Forge 5.0 works the following way:
- The license server is installed and launched in the base stable debian release;
- DDT/MAP tools are installed in the unstable chroot and the remote client directly connects to it.

### Current problems with this configuration

#### Licenceserver

The latest version 5.0-40810 can be downloaded [here](http://www.allinea.com/products/downloads/download-allinea-ddt-and-allinea-map).

The page suggest to use the Ubuntu package for Debian distribution. On Debian Wheezy, the glibc package is too old to run the licenceserver app and ends up with the following errors:   
```
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.15' not found (required by ./licenceserver)
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by ./licenceserver)
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by /opt/allinea/licenceserver/bin/../lib/libddt-util.so.1)
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.15' not found (required by /opt/allinea/licenceserver/bin/../lib/libQtNetwork.so.4)
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by /opt/allinea/licenceserver/bin/../lib/libQtNetwork.so.4)
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.15' not found (required by /opt/allinea/licenceserver/bin/../lib/libQtCore.so.4)
./licenceserver: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by /opt/allinea/licenceserver/bin/../lib/libQtCore.so.4)
```

Instead of the Debian package, use the redhat package, as it is built with an older version of glibc.
-->