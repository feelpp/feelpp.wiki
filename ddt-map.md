# DDT/MAP

## General description
DDT and MAP are tools that help debugging and profiling multi-threaded and multi-processes applications. The licence provides service for up to 8 processes or 8 users.

The licence server is automatically launched on irma-atlas (The licence is bound to irma-atlas). Then you can either use the tools via export display on irma-atlas or use a remote client launched on your local computer.

You can check the server occupancy on the [following web page](http://irma-atlas:4241/status.html)

The application executables are all located in `/opt/allinea/tools/bin`, and some examples and documentation are respectively located in: `/opt/allinea/tools/examples` and `/opt/allinea/tools/doc`.

## Remote connection
If you want to use DDT or MAP remotely, you first have [to install](http://www.allinea.com/products/downloads) the application on your local computer. If the application you want to debug/profile is located in the main system (i.e. not chroots), no additional setup is required.
When you configure the "Remote Installation Directory" you have to put
```
/opt/allinea/tools
```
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

***

**Please be patient**: It might take some time to launch the application. You can avoid having a timeout message being displayed by using the environment variables DDT_NO_TIMEOUT/MAP_NO_TIMEOUT.
They can be set:
- either through the terminal, by exporting the corresponding variable before launching an allinea app (e.g. `export DDT_NO_TIMEOUT=1`)
- either through the interface of the remote client. Once you click run in the interface, you can set up environment variables in the dialog box where you select your application and set up the execution parameters. The textbox is located at the bottom of the window and entitled "Environment variables" (e.g. add `DDT_NO_TIMEOUT=1` to this textbox).  
 
***

## In a nutshell
[Checking the availability:](http://irma-atlas:4241/status.html)
Applications: `/opt/allinea/tools/bin`
