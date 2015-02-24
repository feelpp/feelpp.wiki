## Configuration tips for Tier-X architectures

### SSH access

When connecting to supercomputer, you often end up having to remember automatically generated usernames and frontal server names.   
You can avoid remembering those by using the `.ssh/config` file located in your home directory.

Let's consider the case where you want to login on a supercomputer frontal `frontal.spc.com` with login `loginA`.   
You can add the following entry in your `.ssh/config` file:   
```
host A
 hostname frontal.spc.com
 user loginA
 port 22
```

When using the following command `ssh A`, you will automatically connect to the frontal node, as if you typed `ssh -p 22 loginA@frontal.spc.com`.

### Multi-hop SSH access

In some cases, you won't have direct access to the supercomputer frontal node. Some supercomputers only allow access to their frontal node through a specific server, by filtering IP addresses.
If we call `access-server`, the server that has access to the frontal node; `login1`, your login on `access-server`; `frontal`, the supercomputer frontal node and `login2`, your login on `frontal`; you typically have to execute the following commands to access the frontal node:   
```
$ local_computer: ssh login1@access-server
$ access-server: ssh login2@frontal
$ frontal:
``` 

You can configure ssh to handle multi-hops, when connecting to a remote node, by using the `ProxyCommand` keyword. To handle the previous case, add the following lines in your `.ssh/config` file:
```
Host access-server
  user login1

Host frontal
  user login2
  ProxyCommand ssh -q access-server nc -q0 frontal 22
```