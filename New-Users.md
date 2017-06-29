To use CC systems and tools, you need to set up your environment and licenses for the tools.

# Axel Cluster

Members of the Custom Computing Group have exclusive access to the
Axel Cluster.

Use Axel to run applications that require serious resources (e.g. FPGA
compilation jobs) or dedicated hardware resources that are not
available on your machine (e.g. FPGAs, GPUs, multiple CPUs).

## Storage
On all nodes you should have access to:

 1. /homes/username - your home directory
 2. /vol/cc
 3. /data - temporary directory, not shared between nodes

For CC group members, extra storage is available:
 1. /mnt/ccnas/<username> - no RAID or backup
 2. /mnt/data/cccad3/<username> - RAID 6, no backup



# Connecting

## Linux Servers
   
You should have access to any of our public servers from within the departmental network - see. For example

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

## Windows Servers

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

# Setting Up Your Environment


First, find your shell version with `echo $SHELL`. Then follow either
the C shell or Bash guides below.

## C Shell (tcsh)

If you are using C shell, add the following lines to ~/.cshrc. _Make sure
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
# Matlab
setenv PATH ${PATH}:/vol/cc/opt/MATLAB/R2012b/bin
setenv LD_LIBRARY_PATH "/vol/cc/opt/MATLAB/R2012b/bin":${LD_LIBRARY_PATH}
# CUDA
setenv PATH ${PATH}:"/vol/cc/opt/cuda/bin"
setenv LD_LIBRARY_PATH "/vol/cc/opt/cuda/lib64":${LD_LIBRARY_PATH}
# Intel Compiler
source /vol/cc/opt/intel/composer_xe_2011_sp1.10.319/bin/compilervars.csh intel64
```

## Bash Shell

If you are using bash, add the following lines to ~/.bashrc. _Make sure
to update to the required tool versions_.

```
# Licence server
export LM_LICENSE_FILE=27000@chicken
export XILINXD_LICENSE_FILE=27000@chicken
# Maxcompiler
source /vol/cc/opt/maxeler/maxcompiler-2013.2.2/settings.sh
# Xilinx ISE
source /vol/cc/opt/Xilinx/13.3/ISE_DS/settings64.sh
# Altera Quartus
export QUARTUS_ROOTDIR="/vol/cc/opt/altera/13.0/quartus"
export PATH=${PATH}:/vol/cc/opt/altera/13.0/quartus/bin
# Matlab
export PATH=${PATH}:/vol/cc/opt/MATLAB/R2012b/bin
export LD_LIBRARY_PATH="/vol/cc/opt/MATLAB/R2012b/bin":${LD_LIBRARY_PATH}
# CUDA
export PATH=${PATH}:"/vol/cc/opt/cuda/bin"
export LD_LIBRARY_PATH="/vol/cc/opt/cuda/lib64":${LD_LIBRARY_PATH}
# Intel Compiler
source /vol/cc/opt/intel/composer_xe_2011_sp1.10.319/bin/compilervars.sh intel64
```

## Licenses

A license for the hardware tools is required for building the
hardware designs. You can copy this with:

```
   cp  /vol/cc/opt/Xilinx/license/aurora8b10b.lic ~/.Xilinx/
```

Also, _to circumvent a MaxCompiler bug you must add the following
line_ to your ~/.MaxCompiler_build_user.conf:

```
build.check_xilinx_licenses = false
```

This should allow you to run hardware builds on:
```
cccad*, axel0*, maxnode*, maxstation*, maia*, pictor
```

__Note__ We have a limited number of floating licenses. This
means only a fixed number of hardware builds (around 25) can be
active at the same time. To check license availability use:

```
lmutil lmstat -a | grep ISE
Uers of ISE:  (Total of 25 licenses issued;  Total of 0 licenses in use)
```