# Ensight Gold
## General description
EnSight gold is a software for scientific visualization and data analysis. It is installed though the packaging system on irma-atlas. The licence provides one token of usage, i.e. one user can use EnSight gold at a given time.
### Local usage (on irma-atlas)
To use EnSight via an exported display, simply use:
`ensight100`

If you encounter problems, check:
- if the server is running
`/opt/CEI/license8/bin/slimd8_status`

- if no one is using it.

### On your own computer

Download and install EnSight:
`http://www.ceisoftware.com/download/`

- On linux, put it in your bashrc (set as default on irma-atlas):
`export CEI_HOME=/opt/CEI/`
- On MacOs:
`export CEI_HOME=/Applications/CEI`

You have now to copy the licence file in your own directory.
Considering the CEI_HOME variable is set in your environment:
`scp username@irma-atlas:/opt/CEI/license8/slim8.key $CEI_HOME/license8/slim8.key`

## In a nutshell
Export your CEI_HOME: `export CEI_HOME=/opt/CEI`
Checking the availabilty: `/opt/CEI/license8/bin/slimd8_status`

## Remote connection

The server needs to access the default port 1106 which is blocked by the firewall due to the security policy. A solution is to create a tunnel ssh:
- On the client machine and run
```ensight100.client -cm```
- In another terminal, connect to irma-atlas
```ssh -R 1106:localhost:1106 username@irma-atlas```
- Finally run the ensight server on irma atlas
```ensight100.server -c localhost```

## Note for OS X 10.9 Users
There is a bug causing Ensight to crash on OS X 10.9. To solve it, you can proceed in several ways.
- If you are launching it through Spotlight/Finder/..., execute the following command in a terminal:
`launchctl setenv CEI_FONT_NOSYSTEMFONTS 1`
Or create the `/etc/launchd.conf` file and put:
`setenv CEI_FONT_NOSYSTEMFONTS 1`
For the setenv to survive reboots.

- If you are launching it through a shell, set the following environment variable:
`export CEI_FONT_NOSYSTEMFONTS=1`
