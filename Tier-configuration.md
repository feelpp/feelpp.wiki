## Configuration tips for Tier-X architectures

### SSH access

When connecting to supercomputer, you often end up with having to remember automatically generated usernames and cluster frontal server.   
You can avoid remembering those by using the `.ssh/config` file located in your home directory.

Let's consider the case where you are on a working on a project A on supercomputer `frontal.spc.com` with login `loginAspc007`.   
You can add the following entry in your `.ssh/config` file:   
```
host A.spc
 hostname frontal.spc.com
 user loginAspc007
 port 22
```

When using the following command `ssh A.spc`, you will automatically connected to the frontal node, as if you typed `ssh -p 22 loginAspc007@frontal.spc.com`.