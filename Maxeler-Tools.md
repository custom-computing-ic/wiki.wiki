Many people in our group use the Maxeler compiler and
boards. These speedup the development time by providing a higher
level API to create hardware designs. If you are a BEng, MEng or
MSc student in the Department of Computing, this is probably the
best starting point.

### Documentation

Please check the documents below for information on how to use the Maxeler tools:

 1. Official tutorial, manual, and API: /vol/cc/opt/maxeler/maxcompiler-2013.2.2/docs/
 2. Official example source code: /vol/cc/opt/maxeler/maxcompiler-2013.2.2/examples/
 3. CC group's shared source code on Bitbucket (ask the administrator for access): https://bitbucket.org/customcomputing/dfe-snippets
 4. Our page on MaxelerTools

### Maxeler Virtual Machine

A Maxeler virtual machine image is available in
/vol/cc/opt/maxeler/MaxCompilerVM-2013.2.2.zip.

Copy, extract and import this with any virtual machine
software (e.g. VMWare Player or Oracle VirtualBox).

The image contains all the required setup for simulation builds,
but for hardware builds you will have to use the cccad
servers.

### Maxeler Examples
We collected a set of examples and benchmark designs at https://bitbucket.org/customcomputing/dfe-snippets.

All of these are tested and commented extensively and include useful mini-projects (e.g. various floating-point reduction schemes, sorting networks, resource usage benchmarks).

__Note! This is a private repository so please contact members to gain read access.__

## Building Max4/Maia designs
Building Max4 designs requires an X server: some of the Altera utilities seem to need this to function properly. It seems that for MaxCompiler 2013.2.2 at least the VHDL/netlist generator requires an X server; later compilation stages don't seem to use this.


### Using VNC

This creates a virtual display on the remote server to which the Altera backend can connect. This is more reliable, since everything runs locally on the cccad1 server.

First you must start a VNC server:

```
[user@cccad1 ~]$ vncserver :<port>

New 'cccad1.doc.ic.ac.uk:<port> (user)' desktop is cccad1.doc.ic.ac.uk:<port>

Creating default startup script /homes/user/.vnc/xstartup
Starting applications specified in /homes/user/.vnc/xstartup
Log file is /homes/user/.vnc/cccad1.doc.ic.ac.uk:<port>.log
```
__Note! Replace <port> with a currently unused port number (you will get errors if the port number is already in use).__

Then you must set the DISPLAY environment variable to tell applications which display to connect to and then run the build as usual:

```
[user@cccad1 ~]$ export DISPLAY=cccad1.doc.ic.ac.uk:<port>
[user@cccad1 /path/to/maxeler/project]$ make 
```

## Using Screen


Use screen to run the MaxCompiler build process, independently of your log in shell.
This way you can: create a screen session, start your build, detach, log out and log back in whenever you want to check the build status.

```
[user@cccad1 /path/to/maxeler/project]$ screen
[user@cccad1 /path/to/maxeler/project]$ vncserver :1314  ## start a vnc server on port 1314 (change to whatever)
[user@cccad1 /path/to/maxeler/project]$ export DISPLAY=cccad1.doc.ic.ac.uk:1314
[user@cccad1 /path/to/maxeler/project]$ make build
```

To detach from this screen, press Ctrl-A, then Ctrl-D. You can re-attach to it with:

```
[user@cccad1 /path/to/maxeler/project]$ screen -r
```

Use `screen -ls` to list all active screens then `screen -r` to attach to a specific one:

```
[user@cccad1 /path/to/maxeler/project]$ screen -ls
There are screens on:
	15287.pts-21.cccad1	(Detached)
	32121.pts-52.cccad1	(Detached)
2 Sockets in /var/run/screen/S-user
[user@cccad1 /path/to/maxeler/project]$ screen -r 15287.pts-21.cccad1
```
You can find an informal intro to `screen` [here](http://www.rackaid.com/resources/linux-screen-tutorial-and-how-to/) and more [here](http://en.gentoo-wiki.com/wiki/Screen).