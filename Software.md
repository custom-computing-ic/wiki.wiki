## Software
All nodes run 64-bit CentOS Linux.

MPICH2 is the default MPI implementation for distributed applications.

The following software is installed in /vol/cc/opt :

 1. Intel Composer XE 2011 SP1.10.319
 2. Matlab R2012b
 3. MaxCompiler/MaxGenFD/MaxTCP/MaxVM 2012.1
 4. ModelTech ModelSim SE 6.6a
 5. NVIDIA CUDA SDK 5
 6. SystemC 2.3.0
 7. Xilinx ISE System Edition (with Vivado) 13.3/14.2

| Node     | OS         |
|----------|------------|
| axel04   | Centos 6.3 |
| axel06   | Centos 6.4 |
| axel07   | Ubuntu 14.04|
| axel02   | Centos 6.3 |
| axel01   | Centos 6.3 |
| maxnode1 | Centos 5.5 |
| maxnode2 | Centos 6.3 |
| cccad1   | Centos 6.3 |
| cccad2   | Centos 6.3 |
| cccad3   | Centos 6.3 |

The following MaxelerOS versions are available:


| Node          | MaxelerOS |
|---------------|-----------|
| maxnode01     |    2012.1 |
| maxnode02     |  2013.2.2 |
| maxstation1-2 |  2013.2.2 |
| maia01        |    2013.2 |


A simple way to check the GPU status is to use the NVIDIA system management interface:

```
nvidia-smi -a
```
