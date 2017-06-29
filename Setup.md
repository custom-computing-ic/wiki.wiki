To use CC systems and tools, you need to set up your environment:

 1. Set environment variables
 2. Set up the licenses for the tools

You can find your shell version with `echo $SHELL`. Then follow either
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