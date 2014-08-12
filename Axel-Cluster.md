Members of the Custom Computing Group have exclusive access to the
Axel Cluster.

Use Axel to run applications that require serious resources (e.g. FPGA
compilation jobs) or dedicated hardware resources that are not
available on your machine (e.g. FPGAs, GPUs, multiple CPUs).

## Hardware
| __Node__    | __CPU__                                      | __RAM__                    | __HDD__      | __GPU__         | __FPGA__                    |
|-------------|----------------------------------------------|----------------------------|--------------|-----------------|-----------------------------|
| cccad1      | Dual Xeon X5650 (6-core per CPU) @ 2.67GHz   | 120GB DDR3 @ 1333MHz (ECC) | 1.1TB LVM    | N/A             | N/A                         |
| cccad2      | Dual Xeon X5650 (6-core per CPU) @ 2.67GHz   | 96GB DDR3 @ 1333MHz (ECC)  | 1.6TB RAID10 | N/A             | N/A                         |
| cccad3      | Dual Xeon E5-2650 (8-core per CPU) @ 2.00GHz | 256GB DDR3 @ 1600MHz (ECC) | 2.7TB RAID6  | N/A             | N/A                         |
| axel01~02   | Dual Xeon E5420 (4-core per CPU) @ 2.50GHz   | 16GB DDR2 @ 1066MHz        | 250GB        | GeForce GTX 480 | 6X Alpha-Data ADM-XRC-5T2   |
| axel04      | i7 950 (4-core) @ 3.07GHz                    | 12GB DDR3 @ 1600MHz        | 1TB          | Tesla C2070     | N/A                         |
| axel06      | i7 950 (4-Core) @ 3.07GHz                    | 12GB DDR3 @ 1600MHz        | 1TB          | GeForce GTX 580 | N/A                         |
| axel07      | i7 950 (4-core) @ 3.07GHz                    | 24GB DDR3 @ 1600MHz        | 1TB          | GeForce GTX 580 | N/A                         |
| maxnode1    | Dual Xeon X5650 (6-core per CPU) @ 2.67GHz   | 48GB DDR3 @ 1600MHz (ECC)  | 1TB LVM      | N/A             | 4X MAX3, MaxelerOS 2012.1   |
| maxnode2    | Dual Xeon X5650 (6-core per CPU) @ 2.67GHz   | 48GB DDR3 @ 1600MHz (ECC)  | 1TB LVM      | N/A             | 4X MAX3, MaxelerOS 2013.2.2 |
| maxstation1 | i7 870 (4-core) @ 2.93GHz                    | 16GB DDR3 @ 1600MHz        | 500GB LVM    | N/A             | MAX3, MaxelerOS 2012.2      |
| maxstation2 | i7 870 (4-core) @ 2.93GHz                    | 16GB DDR3 @ 1600MHz        | 500GB LVM    | N/A             | MAX3, MaxelerOS 2013.2.2    |
| maia01      | Dual Xeon E5-2640 (6-core per CPU) @ 2.50GHz | 64GB DDR3 @ 1333MHz (ECC)  | 1TB RAID 1   | N/A             | 6X MAX4, MaxelerOS 2013.2.2 |
| pictor      | i7 950 (4-core) @ 3.07GHz                    | 12GB DDR3 @ 1600MHz        | 1TB          | GeForce GTX 580 | 4X Alpha-Data ADM-XRC-6T1   |

All nodes are supported by UPS (Uninterrupted Power Supply) and connected through a dedicated Gigabit Ethernet switch.

## Access Policy
Most of our resources are accessible to everyone working with the group but a few are reserved for PhD students and staff.


| __Node__                 | __Policy__        | __Usage__                                    |
|--------------------------|-------------------|----------------------------------------------|
|                          |                   |                                              |
| cccad1                   | for everybody     | multi-threaded jobs                          |
| cccad2, cccad3           | for PhDs or staff | multi-threaded jobs                          |
| maxnode1~2               | for everybody     | test Maxeler Vectis designs                  |
| maia01                   | for everybody     | test Maxeler Maia designs                    |
| axel0*                   | for everybody     | test GPU designs                             |
| maxstation1, maxstation2 | for everybody     | develop and test Maxeler designs             |
| pictor                   | for everybody     | in WPL for demos and Xilinx Virtex-6 designs |

__Note__ Please do not run hardware builds on maia01, maxnode1-2, maxstation1-2. These machines are specifically allocated for test runs.

## Storage
On all nodes you should have access to:

 1. /homes/username - your home directory
 2. /vol/cc
 3. /data - temporary directory, not shared between nodes

For CC group members, extra storage is available:
 1. /mnt/ccnas/<username> - no RAID or backup
 2. /mnt/data/cccad3/<username> - RAID 6, no backup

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

A simple way to check the GPU status is to use the NVIDIA system management interface:

```
nvidia-smi -a
```
