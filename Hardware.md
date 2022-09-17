Please check our [[Access Policy]] to these machines - we reserve the right to kill any jobs which do not respect this.

### Server Nodes
The following hardware is available on our cluster. 

| __Node__    | __Date__ | __Size__ | __Hardware__                                                                 |
|-------------|----------|----------|------------------------------------------------------------------------------|
| __Manager_Node__     ||||                                     
| cccad1      | 2010.    | 1U.      | Dual X5650, 120GB DDR3-1333 , 1.1TB HDD                                      |
| __Compute_Nodes__ ||||  
| __CPU Nodes__ ||||  
| cccad4      | 2015.    | 2U.      | E5-2620 v3, 192GB 2133MT/s DDR4, 11TB HDD RAID6                              |
| cccad5      | 2018.    | 2U.      | Dual Gold 6154, 768GB 2666MT/s DDR4, 128GB SSD RAID1                         |
| __GPU Nodes__ |||| 
| ccgpu1      | 2018.    | 1U.      | Dual X5690, 96GB DDR3-1333, 1TB HDD RAID1, GTX 1080 Ti                    | 
| ccgpu2      | 2019.    | 1U.      | Dual X5690, 96GB DDR3-1333, 1TB HDD RAID1, GTX 1080 Ti                    | 
| ccgpu3      | 2018.    | 2U.      | Dual Silver 4110, 192GB 2666MT/s DDR4, 3.5TB HDD RAID10, 500GB SSD RAID1, GTX 1080 Ti x3, RTX 2080 Ti, Titan X, Titan Xp       |
| ccgpu4      | 2022.    | 2U.      | AMD 32 Core 3rd Gen EPYC™ 7543 Single/Dual Socket, 512GB (Crucial 64GB 3200 MHz ECC DDR4 Server), 960GB Samsung PM9A3 2.5" U.2 Enterprise SSD/Solid State Drive, **3XS** Gigabyte NVIDIA GeForce RTX 3090 24GB TURBO Ampere x4 |
| ccgpu5      | 2022.    | 2U.      | AMD 32 Core 3rd Gen EPYC™ 7543 Single/Dual Socket, 512GB (Crucial 64GB 3200 MHz ECC DDR4 Server), 960GB Samsung PM9A3 2.5" U.2 Enterprise SSD/Solid State Drive, **3XS** Gigabyte NVIDIA GeForce RTX 3090 24GB TURBO Ampere x4 |
| __FPGA Nodes__ |||| 
| maia01      | 2013.    | 1U.      | Dual E5-2640, 64GB DDR3-1333 , 1TB HDD RAID 1                               |
| lima01      | 2018.    | 1U.      | Dual E5-2643, 128GB DDR4-2400 , 300GB HDD RAID 1 , MAX5                         |
| __Other Node__ |||| 
| groq-ws01   | 2022.    | N/A.     | GroqCard, AMD Ryzen 9 3900, 128GB RAM                                                     |
| __Retired Nodes__ |||| 
| cccad2      | 2011.    | 1U.      | Dual X5650, 96GB DDR3-1333 , 1.6TB HDD RAID10,                               |
| cccad3      | 2012.    | 1U.      | Dual E5-2650, 256GB DDR3-1600 , 2.7TB HDD RAID6 + 3TB RAID0                  |
| maxstation1 | 2005?    | N/A.     | i7 870, 16GB DDR3-1600      , 512GB SSD, MAX3                                  |
| maxstation2 | 2005?    | N/A.     | i7 870, 16GB DDR3-1600      , 512GB SSD  , MAX3                                  |
| mpcx01      | 2013.    | 1U.      | 8 x Maxeler Maia DFEs (Stratix V FPGA, 48 GB DRAM)                           |
| mpcx02      | 2013.    | 1U.      | 8 x Maxeler Maia DFEs (Stratix V FPGA, 48 GB DRAM)                           |
| mpcx03      | 2013.    | 1U.      | 8 x Maxeler Maia DFEs (Stratix V FPGA, 48 GB DRAM)                           |


All nodes are supported by UPS (Uninterrupted Power Supply) and connected through a dedicated Gigabit Ethernet switch.

### Shared Partitions
The following partitions are shared between our cluster. 

| __Server__  | __Host Mount (Server)__         |__Mount Point (Client)__    |__Size__  |
|-------------|---------------------------------|----------------------------|----------|
| cccad1      | /data                           | /mnt/data/cccad1           | 450GB    |
| cccad4      | /home (RAID6)                   | /mnt/data/cccad4           | 11TB    |
| ccnas       | /share/MD0_DATA  (RAID0)        | /mnt/ccnas                 | 1.8TB    |
| ccnas2      | /export/vol/bdp  (RAID6)        | /mnt/ccnas2/bdp            | 40TB     |
| ccnas2      | /export/vol/tdp  (RAID6)        | /mnt/ccnas2/tdp            | 25TB     |
| __Retired__ |||| 
| cccad3      | /home (RAID6)                   | /mnt/data/cccad3           | 2.7TB    |
| cccad3      | /scratch (RAID0)                | /mnt/data/cccad3_scratch   | 2.7TB    |

All these partitions (except the retired ones) are available to use. 

Please note the above partitions (except `/mnt/ccnas2/bdp`) do not have data replications and you need to back up your own data. 

__Also, `tdp` on ccnas2 only provides temporary storage. If your file is not accessed for 90 days, it will be deleted automatically.__