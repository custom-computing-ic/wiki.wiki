Many people in our group use the Maxeler compiler and
boards. If you are a BEng, MEng or MSc student in the Department of Computing, this is probably the
best starting point.

## Documentation and Resources

Please check the documents below for information on how to use the Maxeler tools:

 1. Official tutorial, manual, and API: /vol/cc/opt/maxeler/maxcompiler-*/docs/
 2. Official example source code: /vol/cc/opt/maxeler/maxcompiler-*/examples/
 3. This page includes information specific to our setup

Great resources are also:

1. our [dfe-snippets repository](https://github.com/custom-computing-ic/dfe-snippets) containing many 
designs, useful scripts, tools and examples; this is an open source project and we encourage feedback, 
and contributions from all users
2. the [CC GitHub Repositories](https://github.com/custom-computing-ic)
2. the [Maxeler github page](https://github.com/maxeler)
3. the [Maxeler App Gallery](http://appgallery.maxeler.com/#/) 

## Maxeler Virtual Machine

Maxeler virtual machine images are available in
/vol/cc/opt/maxeler/MaxCompilerVM-*.zip. The VM is useful
for working locally, for example while doing tutorials, but
ultimately we recommend to use the CC Cluster as early as possible
to prevent issues arising late in the process due to environment mismatch.

Copy, extract and import this with any virtual machine
software (e.g. VMWare Player or Oracle VirtualBox).

The image contains all the required setup for simulation builds and runs,
but for hardware builds you will have to use the cccad servers.

## Environment Setup on CC Cluster

To use the tools for simulation on the CC Cluster and, eventually,
to build your designs in hardware and run them on Maxeler devices you
must set up your environment.

First, find your shell version with `echo $SHELL`. Then follow either
the C shell or Bash guides below.

If you use C shell, add the following lines to ~/.cshrc. _Make sure
to update to the required tool versions_.

```
# Licence server
setenv LM_LICENSE_FILE 27000@chicken
setenv XILINXD_LICENSE_FILE 27000@chicken
# Ant Home
export ANT_HOME=/usr/share/ant
# Maxcompiler
source /vol/cc/opt/maxeler/maxcompiler-2021.1/settings.sh
# Xilinx Vivado
source /vol/cc/opt/Xilinx/2019.2/Vivado/2019.2/settings64.sh
# Altera Quartus
setenv QUARTUS_ROOTDIR "/vol/cc/opt/altera/13.1/quartus"
setenv PATH ${PATH}:/vol/cc/opt/altera/13.1/quartus/bin
```

If you use bash, add the following lines to ~/.bashrc. _Make sure
to update to the required tool versions_.

```
# MaxCompiler Version
export MAXCOMPILER_VERSION="2021.1"
# Licence server
export VIVADO_VERSION="2019.2"
export LM_LICENSE_FILE=27000@chicken
export XILINXD_LICENSE_FILE=27000@chicken
# Ant Home
export ANT_HOME=/usr/share/ant
# Maxcompiler
source /vol/cc/opt/maxeler/maxcompiler-$MAXCOMPILER_VERSION/settings.sh
# Xilinx Vivado
source /vol/cc/opt/Xilinx/$VIVADO_VERSION/Vivado/$VIVADO_VERSION/settings64.sh
# Altera Quartus
export QUARTUS_ROOTDIR="/vol/cc/opt/altera/13.1/quartus"
export PATH=${PATH}:/vol/cc/opt/altera/13.1/quartus/bin
# JAVA_HOME
export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")
# maxIDE2
alias maxide2="/vol/cc/opt/maxeler/maxide-2.0-$MAXCOMPILER_VERSION/maxide2"
# MaxPower
export MAXPOWERDIR=/vol/cc/opt/maxeler/MaxPower-$MAXCOMPILER_VERSION
```

To check your setup is correct, log in to cccad1 and run MaxIDE. 
Import one of the tutorials and run it in simulation - check
the maxcompiler manual for instructions on how to do this. For example:

```
ssh -Y shell4.doc.ic.ac.uk  # only necessary if running from outside the College network
ssh -Y cccad2
maxide2
```

## Building Maia designs

Building Maia designs requires an X server: Altera utilities need this to function.

### Using X Forwarding

A simple option, is to enable X forwarding from a local machine _with an active X server_,
for example a lab machine, or your own desktop:

```
ssh -X cccad1
cd /path/to/build/directory
make build
```

Note though that because the process dependes on the network
connection between your client and the build machine, it may not be 
very reliable: the build process can last anywhere between 1 hour to a few days,
and maintaining a permanent connection throughout is somewhat unlikely.

### Using X2Go

You can create a virtual, local display on the remote server to which the Maxeler backend can run on. This is reliable, since everything runs locally on the build machine.

You need to first download X2Go client on your local machine:
https://wiki.x2go.org

After the installation, you have to create a local profile with the following steps:
1. Click `Session` -> `New session`.
2. Put the hostname of the remote server that you want to connect to, such as `cccad2.doc.ic.ac.uk` as `Host`.
3. Put your userID as `Login`.
4. Select `XFCE` as `Session type`.
5. Click `OK`.

Then you can connect to the remote machine by doubling the profile. It should prompt for your CC group password.	 



### Using Screen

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

To detach from this screen, use Ctrl-A, then Ctrl-D.

To reattach, use `screen -ls` lists active screens then `screen -r` to attach to a specific one:

```
[user@cccad1 /path/to/maxeler/project]$ screen -ls
There are screens on:
	15287.pts-21.cccad1	(Detached)
	32121.pts-52.cccad1	(Detached)
2 Sockets in /var/run/screen/S-user
[user@cccad1 /path/to/maxeler/project]$ screen -r 15287.pts-21.cccad1
```
You can find an informal intro to `screen` [here](http://www.rackaid.com/resources/linux-screen-tutorial-and-how-to/) and more [here](http://en.gentoo-wiki.com/wiki/Screen).

A good alternative to screen is [tmux](https://github.com/tmux/tmux/wiki).

