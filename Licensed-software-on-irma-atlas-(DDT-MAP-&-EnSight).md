## General
There are several licensed software that are installed on irma-atlas. All of them require the launch of a licence server (They are automatically launched using startup scripts).
All the applications are installed in /opt in the main system (not in chroots).

## DDT/MAP
### General description
DDT and MAP are tools that help debugging and profiling multi-threaded and multi-processes applications. The licence provides service for up to 8 processes or 8 users.

The licence server is automatically launched on irma-atlas (The licence is bound to irma-atlas). Then you can either use the tools via export display on irma-atlas or use a remote client launched on your local computer.

You can check the server occupancy on the [following web page](http://irma-atlas:4241/status.html)

The application executables are all located in `/opt/allinea/tools/bin`, and some examples and documentation are respectively located in: `/opt/allinea/tools/examples` and `/opt/allinea/tools/doc`.

### Remote connection
If you want to use DDT or MAP remotely, you first have [to install](http://www.allinea.com/products/downloads) the application on your local computer. If the application you want to debug/profile is located in the main system (i.e. not chroots), no additional setup is required.
When you configure the "Remote Installation Directory" you have to put
```
/opt/allinea/tools
```
If your application is located in a chroot, you have to modify the way the local client will connect to irma-atlas, so that your application is launched in the correct chroot environment. To do so, you have to create/modify a file named `~/.allinea/remote-exec` and use the following template file:  
```
#!/bin/sh
HOSTNAME=$1
shift
ssh $HOSTNAME schroot -c <chroot> $*
```
Where `<chroot>` is the chroot environment in which you want to execute the application.

### In a nutshell  
[Checking the availability:](http://irma-atlas:4241/status.html)
Applications: `/opt/allinea/tools/bin`

## Ensight Gold
### General description
EnSight gold is a software for scientific visualization and data analysis. It is installed though the packaging system on irma-atlas. The licence provides one token of usage, i.e. one user can use EnSight gold at a given time.
#### Local usage (on irma-atlas)
To use EnSight via an exported display, simply use:
`ensight100`

If you encounter problems, check:
- if the server is running
`/opt/CEI/license8/bin/slimd8_status`

- if no one is using it.

#### On your own computer

Download and install EnSight:
`http://www.ceisoftware.com/download/`  

- On linux, put it in your bashrc (set as default on irma-atlas):
`export CEI_HOME=/opt/CEI/`  
- On MacOs:
`export CEI_HOME=/Applications/CEI`

You have now to copy the licence file in your own directory.
Considering the CEI_HOME variable is set in your environment:
`scp username@irma-atlas:/opt/CEI/license8/slim8.key $CEI_HOME/license8/slim8.key`

### In a nutshell
Export your CEI_HOME: `export CEI_HOME=/opt/CEI`  
Checking the availabilty: `/opt/CEI/license8/bin/slimd8_status`

### Remote connection

The server needs to access the default port 1106 which is blocked by the firewall due to the security policy. A solution is to create a tunnel ssh:
- Install ensight on the client machine and run the client
```user@client$ ensight100.client -cm```
- In another terminal, connect to irma-atlas
```user@irma-atlas$ ssh 1106:localhost:1106 username@irma-atlas```
- Launch the ensight server
```ensight100.server -c localhost```

### Note for OS X 10.9 Users
There is a bug causing Ensight to crash on OS X 10.9. To solve it, you can proceed in several ways.  
- If you are launching it through Spotlight/Finder/..., execute the following command in a terminal:  
`launchctl setenv CEI_FONT_NOSYSTEMFONTS 1`  
Or create the `/etc/launchd.conf` file and put:  
`setenv CEI_FONT_NOSYSTEMFONTS 1`  
For the setenv to survive reboots.

- If you are launching it through a shell, set the following environment variable:  
`export CEI_FONT_NOSYSTEMFONTS=1`

## Meshgems
### General description
Meshgems is a collection of tools for mesh processing: optimizing, cleaning, tetrahedralizing, hexahedralizing and adapting 3D meshes. The licence provides one token of usage per tool, i.e. only one user can use one of the tools at a given time.

You can check the availability of each application using the following command (in the main system, not chroots):
`/opt/DISTENE/DLim/scripts/distene.sh status`

The different tools provided by meshgems are all located in the following directory:
`/opt/DISTENE/MeshGems-1.2/Products/bin`
To launch one of them you just have to launch the corresponding `run_*` script.

### In a nutshell
Checking the availability: `/opt/DISTENE/DLim/scripts/distene.sh status`  
Optimize meshes: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-surfopt.sh`  
Clean meshes: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-cleaner.sh`  
Tetrahedralize: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-tetra.sh`  
Hexahedralize: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-hexa.sh`  
Adapatative mesh generation: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-adapt.sh`