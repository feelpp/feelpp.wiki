## General
There are several licensed softwares that are installed on irma-atlas. They usually require the launch of a license server to operate.

## DDT/MAP
### General description
DDT and MAP are tools that help debugging and profiling multi-threaded and multi-processes applications. The licence provides service for up to 8 processes or 8 users.

They both require the same licence server to be launched prior to execution. The licence server is the following executable and does not require any options to be launched:   
`/opt/allinea/tools/bin/licenceserver`  
Once it is launched, you can check the server status with the following web page:  
`http://irma-atlas:4241/status.html`

The application executables are all located in `/opt/allinea/tools/bin`, and some examples and documentation are respectively located in: `/opt/allinea/tools/examples` and `/opt/allinea/tools/doc`.

### Remote connection
If you want to use DDT or MAP remotely, you first have to install the application on your local computer. If the application you want to debug/profile is located in the main system (i.e. not chroots), no additional setup is required.  
If your application is located in a chroot, you have to modify the way the local client will connect to irma-atlas, so that your application is launched in the correct chroot environment. To do so, you have to create/modify a file named `~/.allinea/remote-exec` and use the following template file:  
    
    #!/bin/sh
    HOSTNAME=$1
    shift
    ssh $HOSTNAME schroot -c <chroot> $*

Where `<chroot>` is the chroot environment in which you want to execute the application.

### In a nutshell
Licence server: `/opt/allinea/tools/bin/licenceserver`   
Checking the server: `http://irma-atlas:4241/status.html`  
Applications: `/opt/allinea/tools/bin`

## Ensight Gold
### General description
EnSight gold is a software for scientific visualization and data analysis. It is installed though the packaging system on irma-atlas. The licence provides one token of usage, i.e. one user can use EnSight gold at a given time.

The licence server can be accessed by three commands (available for all users):  
`/opt/CEI/license8/bin/slimd8_{start|status|stop}`

But before using the license server, you must first export a variable named CEI_HOME pointing to the root directory of the license server:  
`export CEI_HOME=/opt/CEI`  
(to simplify the process, you can put it in your .bashrc file)

If you want to use EnSight, first check if the licence server is launched with `slimd8_status`, and launch it if necessary with `slimd8_start`.

You should also be able to use EnSight on your local computer, because we are using a floating license. There are two type of licence for EnSight: node-locked and floating licenses. Node-locked licenses only allow the launch of EnSight on the node for which the license was bought and floating licenses are shared licenses that allow to launch EnSight from an other computer (authenticating through the server licence on irma-atlas).

To install EnSight and the license server on your local computer, just follow the links below:  
`http://www.ceisoftware.com/download-slim/`  
`http://www.ceisoftware.com/download/`  
Then you must export the CEI_HOME variable like previously explained (usually `/opt/CEI` on Linux or `/Applications/CEI` on MacOS), and copy the licence key from irma-atlas. The key is the file named: `/opt/CEI/licence8/slim8.key` and must be copied in `${CEI_HOME}/licence8` on your local computer. Then you should be all set to use EnSight either locally or remotely.

You can also check if the token available for EnSight is already taken by another person by using the `slimd8_status` command, if so you will have to wait for the person using EnSight to close the app.

### In a nutshell
Export your CEI_HOME: `export CEI_HOME=/opt/CEI`  
Licence server: `/opt/CEI/license8/bin/slimd8_{start|status|stop}`

### Note for OS X 10.9 Users
There is a bug causing Ensight to crash on OS X 10.9.
To solve it, set the following environment variable:  
`setenv CEI_FONT_NOSYSTEMFONTS 1`

## Meshgems
### General description
Meshgems is a collection of tools for mesh processing: optimizing, cleaning, tetrahedralizing, hexahedralizing and adapting 3D meshes. The licence provides one token of usage per tool, i.e. only one user can use one of the tools at a given time.

The licence server can be launched using the following commands (first check that nobody launched it with the status statement):  
`/opt/DISTENE/DLim/scripts/distene.sh {start|status|stop}`

The different tools provided by meshgems are all located in the following directory:
`/opt/DISTENE/MeshGems-1.2/Products/bin`
To launch one of them you just have to launch the corresponding `run_*` script.

### In a nutshell
Licence server: `/opt/DISTENE/DLim/scripts/distene.sh {start|status|stop}`  
Optimize meshes: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-surfopt.sh`  
Clean meshes: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-cleaner.sh`  
Tetrahedralize: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-tetra.sh`  
Hexahedralize: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-hexa.sh`  
Adapatative mesh generation: `/opt/DISTENE/MeshGems-1.2/Products/bin/run_mg-adapt.sh`