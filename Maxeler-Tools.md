Many people in our group use the Maxeler compiler and
boards. If you are a BEng, MEng or MSc student in the Department of Computing, this is probably the
best starting point.

### Documentation and Resources

Please check the documents below for information on how to use the Maxeler tools:

 1. Official tutorial, manual, and API: /vol/cc/opt/maxeler/maxcompiler-*/docs/
 2. Official example source code: /vol/cc/opt/maxeler/maxcompiler-*/examples/
 3. This page includes information specific to our setup

Great resources are also:

1. our [dfe-snippets repository](https://github.com/custom-computing-ic/dfe-snippets) containing many 
designs, useful scripts, tools and examples
2. the [Maxeler github page](https://github.com/maxeler)
3. the [Maxeler App Gallery](http://appgallery.maxeler.com/#/) 

### Environment Setup

To use the tools you must set up your environment correctly.

First, find your shell version with `echo $SHELL`. Then follow either
the C shell or Bash guides below.

If you use C shell, add the following lines to ~/.cshrc. _Make sure
to update to the required tool versions_.

```
# Licence server
setenv LM_LICENSE_FILE 27000@chicken
setenv XILINXD_LICENSE_FILE 27000@chicken
# Maxcompiler
source /vol/cc/opt/maxeler/maxcompiler-2013.2.2/settings.csh
# Xilinx ISE
source /vol/cc/opt/Xilinx/13.3/ISE_DS/settings64.csh
# Altera Quartus
setenv QUARTUS_ROOTDIR "/vol/cc/opt/altera/13.1/quartus"
setenv PATH ${PATH}:/vol/cc/opt/altera/13.1/quartus/bin

```

If you use bash, add the following lines to ~/.bashrc. _Make sure
to update to the required tool versions_.

```
# Licence server
export LM_LICENSE_FILE=27000@chicken
export XILINXD_LICENSE_FILE=27000@chicken
# Maxcompiler
source /vol/cc/opt/maxeler/maxcompiler-2015.2/settings.sh
# Xilinx ISE
source /vol/cc/opt/Xilinx/13.3/ISE_DS/settings64.sh
# Altera Quartus
export QUARTUS_ROOTDIR="/vol/cc/opt/altera/13.0/quartus"
export PATH=${PATH}:/vol/cc/opt/altera/13.0/quartus/bin
```

To check your setup is correct, log in to cccad1 and run MaxIDE. 
Import one of the tutorials and run it in simulation - check
the maxcompiler manual for instructions on how to do this. For example:

```
ssh -X shell4.doc.ic.ac.uk  # only necessary if running from outside the College network
ssh -X cccad1
maxide
```

### Maxeler Virtual Machine

A Maxeler virtual machine images are available in
/vol/cc/opt/maxeler/MaxCompilerVM-*.zip.

Copy, extract and import this with any virtual machine
software (e.g. VMWare Player or Oracle VirtualBox).

The image contains all the required setup for simulation builds and runs,
but for hardware builds you will have to use the cccad servers.

### Maxeler Examples

We collected a set of examples and benchmark designs at https://github.com/custom-computing-ic/dfe-snippets.

All of these are tested and commented extensively and include useful mini-projects (e.g. various floating-point reduction schemes, sorting networks, resource usage benchmarks).

__This is a public repository enjoy!__

## Building Maia designs

Building Maia designs requires an X server: some of the Altera utilities seem to need this to function properly. It seems that at least the VHDL/netlist generator requires an X server; later compilation stages don't seem to use this.

### Using VNC

You can create a virtual, local display on the remote server to which the Altera backend can connect. This is more reliable, since everything runs locally on the build machine.

You start a VNC server with:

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

> Note #1: Hostname (i.e. `cccad1.doc.ic.ac.uk`) should be the name of the machine you are logging on
>
> Note #2: Update VNC port (i.e. `1314`) as necessary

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

