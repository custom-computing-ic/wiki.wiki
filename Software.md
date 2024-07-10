All nodes run 64-bit operating systems:

| Node     | OS         | MaxelerOS/ CUDA |
|----------|------------|-----------|
| cccad1   | Centos 6.10 | N/A |
| cccad4 - 5   | Centos 7.0 | N/A |
| ccgpu3   | Ubuntu 20.04 | CUDA 10.1 |
| ccgpu4   | Ubuntu 20.04 | CUDA 11 |
| ccgpu5   | Ubuntu 20.04 | CUDA 11 |
| maia01 | Centos 6.4 | 2015.2 |
| lima01 | Centos 7.0 | 2017.2 |

The following software is installed in /vol/cc/opt :

 1. Intel Composer XE 2011 SP1.10.319
 2. Matlab R2012b
 3. MaxCompiler/MaxGenFD/MaxTCP/MaxVM 2015.1
 4. ModelTech ModelSim SE 6.6a
 5. NVIDIA CUDA SDK 5
 6. SystemC 2.3.0
 7. Xilinx Vivado Design Suite, up to 2019.02
 8. Intel Quartus

The following software is installed in /mnt/ccnas2/bdp/opt/
 1. Xilinx Tools (Vitis/Vivado) 2020.02
 2. Xilinx Tools (Vitis/Vivado) 2021.01
 3. Xilinx Tools (Vitis/Vivado) 2021.02
 4. Xilinx Tools (Vitis/Vivado) 2022.01
 5. Intel Tools (Quartus, oneAPI) 21.2
 6. Intel Tools (Quartus, oneAPI) 21.4

A simple way to check the GPU status is to use the NVIDIA system management interface:

```
nvidia-smi -a
```

### Additionally installed on cccad3

3. igraph 0.7.1 (/opt/igraph-0.7.1/)
4. Python 2.7.3 (/opt/Python-2.7.3/)
5. oprofile 1.0.0 (/usr/local/bin/op*)
6. cmake 3.2.2 (/opt/cmake/bin/cmake)
7. clang built from sources on 11.04.2015 (/opt/clang/) - this includes static analyzer tool

## Environment Setup

You may need to configure your environment to access the tools, for example for bash you could
add the following lines to ~/.bashrc:

```
# Matlab
setenv PATH ${PATH}:/vol/cc/opt/MATLAB/R2012b/bin
setenv LD_LIBRARY_PATH "/vol/cc/opt/MATLAB/R2012b/bin":${LD_LIBRARY_PATH}
# CUDA
setenv PATH ${PATH}:"/vol/cc/opt/cuda/bin"
setenv LD_LIBRARY_PATH "/vol/cc/opt/cuda/lib64":${LD_LIBRARY_PATH}
# Intel Compiler
source /vol/cc/opt/intel/composer_xe_2011_sp1.10.319/bin/compilervars.csh intel64
```

or for C shell you could add the following to your ~/.cshrc:

```
# Matlab
setenv PATH ${PATH}:/vol/cc/opt/MATLAB/R2012b/bin
setenv LD_LIBRARY_PATH "/vol/cc/opt/MATLAB/R2012b/bin":${LD_LIBRARY_PATH}
# CUDA
setenv PATH ${PATH}:"/vol/cc/opt/cuda/bin"
setenv LD_LIBRARY_PATH "/vol/cc/opt/cuda/lib64":${LD_LIBRARY_PATH}
# Intel Compiler
source /vol/cc/opt/intel/composer_xe_2011_sp1.10.319/bin/compilervars.csh intel64
```

## License server

The license server holds our licenses for all the tools.

It is currently `chicken.doc.ic.ac.uk`.

It tends to go down every once in a while...

To use the license, put the following line in .bashrc.

```
export XILINXD_LICENSE_FILE=27000@chicken.doc.ic.ac.uk
```
