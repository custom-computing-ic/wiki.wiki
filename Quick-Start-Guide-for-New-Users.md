To use CC systems and tools, you need to set up your environment and licenses for the tools.

## CC Cluster

Members of the Custom Computing Group have exclusive access to the
CC Cluster. Once a DoC account is created, please contact your supervisor
or administrator to enable access to the CC Cluster.

The CC Cluster consists of several high performance servers, including traditional 
CPU servers and machines with GPUs and FPGAs. You can find details on the [[Software]] and [[Hardware]] pages.
The machines have access to several shared, networked storage areas, described below, as well as fast local storage. 

The CC Cluster is dedicated to running applications that require serious resources (e.g. FPGA
compilation jobs) or dedicated hardware resources that are not
available on your machine (e.g. FPGAs, GPUs, multiple CPUs).

### Storage
On all nodes you should have access to:

 1. /homes/username - your home directory managed by DOC
 2. /vol/cc - our group's shared directory, used for tools

For CC group members, extra storage is available:
 1. /mnt/ccnas2/bdp/<username> - RAID 6, no backup, 3TB is allocated to each user
 2. /mnt/ccnas2/tdp/<username> - RAID 6, no backup, 25TB, data unaccessed for 90 days will be deleted


## Connecting

### Linux Servers
   
You should have access to any of our public servers from within the departmental network. For example

```
ssh shell4.doc.ic.ac.uk
ssh cccad1
```

If your account has just been created we advise that you change the
default password (which you will have received in a separate e-mail).

If you are using any graphical utilities (e.g. MaxIDE), then you
must '''enable X forwarding (-X)''':

```
ssh -X shell4.doc.ic.ac.uk
ssh -X cccad1
```

### Using X2Go

You can create a virtual, local display on the remote server to which your software can run on. This is reliable, since everything runs locally on the build machine.

You need to first download X2Go client on your local machine:
https://wiki.x2go.org

The package is available on Windows, Linux and Mac.

After the installation, you have to create a local profile with the following steps:
1. Click `Session` -> `New session`.
2. Put the hostname of the remote server that you want to connect to, such as `cccad2.doc.ic.ac.uk` as `Host`.
3. Put your userID as `Login`.
4. Select `XFCE` as `Session type`.
5. Click `OK`.

Then you can connect to the remote machine by doubling the profile. It should prompt for your CC group passwor

Note that this connection only works if you are in the College network.

### Windows Servers

DoC runs a Windows server that anyone can login to using remote
desktop (RDP), with, most importantly, MS Office.

It's officially documented here: https://www.doc.ic.ac.uk/csg/guides/remoteaccess/wints

To login use

```
rdesktop -z -u <USERNAME> -d WIN -g 1280x1024 ts
```

__Note__:

  1. the domain is "WIN" (alternatively, prefix your username with "WIN\<USERNAME>")
  2. AFAIK this ts server is only accessible within IC, so you have to go through shell


## Setting Up Your Environment

Your environment setup depends on the tools you plan to use.
Please check the relevant pages for how to set these up:
1. [Maxeler Tools Setup](https://github.com/custom-computing-ic/wiki/wiki/Maxeler-Tools#environment-setup-on-axel-cluster)
2. [CUDA, Matlab, Intel Compilers](https://github.com/custom-computing-ic/wiki/wiki/Software#environment-setup)

### Licenses

If you are planning to build hardware designs using the Xilinx tools, 
copy the Xilinx license with:

```
cp  /vol/cc/opt/Xilinx/license/aurora8b10b.lic ~/.Xilinx/
```

Also, if you plan to use MaxCompiler, _to circumvent a bug on older versions, you must add the following
line_ to your ~/.MaxCompiler_build_user.conf:

```
build.check_xilinx_licenses = false
```

This should allow you to run hardware builds on all machines.

__Note__ We have a limited number of floating licenses. This
means only a fixed number of hardware builds (around 25) can be
active at the same time. To check license availability use:

```
lmutil lmstat -a | grep ISE
Uers of ISE:  (Total of 25 licenses issued;  Total of 0 licenses in use)
```