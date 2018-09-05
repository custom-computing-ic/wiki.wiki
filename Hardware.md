Please check our [[Access Policy]] to these machines - we reserve the right to kill any jobs which do not respect this.

### Server Nodes
The following hardware is available on our cluster. 

| __Node__    | __Hardware__                                                                 |
|-------------|------------------------------------------------------------------------------|
| __Compute Node__ ||                                     
| cccad1      | Dual X5650, 120GB DDR3-1333 , 1.1TB HDD                                      |
| cccad2      | Dual X5650, 96GB DDR3-1333 , 1.6TB HDD RAID10,                               |
| cccad3      | Dual E5-2650, 256GB DDR3-1600 , 2.7TB HDD RAID6 + 3TB RAID0                  |
| cccad4      | E5-2620 v3, 192GB 2133MT/s DDR4, 4TB HDD                                     |
| cccad5      | Dual Gold 6154, 768GB 2666MT/s DDR4, 128GB SSD RAID1                         |
| __GPU Node__ || 
| ccgpu1      | Dual X5690, 96GB DDR3-1333, 1TB HDD RAID1, Tesla C1060 x2                    | 
| ccgpu2      | Dual Silver 4110, 192GB 2666MT/s DDR4, 3.5TB HDD RAID10, GTX 1080 Ti x4, Titan X, Titan Xp       |
| ~~axel01~02~~   | ~~Dual E5420, 16GB DDR2-1066, 250GB, GTX 480, 6X ADM-XRC-5T2~~                   |
| ~~axel04~~      | ~~i7 950                  , 12GB DDR3-1600      , 1TB HDD       ,  Tesla C2070~~ |
| ~~axel06~~      | ~~i7 950                  , 12GB DDR3-1600      , 1TB HDD       ,   GTX 580~~    |
| ~~axel07~~      | ~~i7 950  , 24GB DDR3-1600      , 1TB HDD       ,   GTX 580,~~                   |
| __FPGA Node__ || 
| maxnode1    | Dual X5650, 48GB DDR3-1600 , 1TB HDD    , 4X MAX3                            |
| maxnode2    | Dual X5650, 48GB DDR3-1600 , 1TB HDD    , 4X MAX3                            |
| maxstation1 | i7 870, 16GB DDR3-1600      , 500GB  , MAX3                                  |
| maxstation2 | i7 870, 16GB DDR3-1600      , 500GB  , MAX3                                  |
| maia01      | Dual E5-2640, 64GB DDR3-1333 , 1TB HDD RAID 1                               |
| mpcx01      | 8 x Maxeler Maia DFEs (Stratix V FPGA, 48 GB DRAM)                           |
| mpcx02      | 8 x Maxeler Maia DFEs (Stratix V FPGA, 48 GB DRAM)                           |
| mpcx03      | 8 x Maxeler Maia DFEs (Stratix V FPGA, 48 GB DRAM)                           |
| lima01      | Dual E5-2643, 128GB DDR4-2400 , 300GB HDD RAID 1 , MAX5                         |
| ~~pictor~~      | ~~i7 950, 12GB DDR3-1600      , 1TB HDD       ,   GTX 580, 4X ADM-XRC-6T1~~      |

All nodes are supported by UPS (Uninterrupted Power Supply) and connected through a dedicated Gigabit Ethernet switch.

### Shared Partitions
The following partitions are shared between our cluster. 

| __Server__  | __Host Mount (Server)__         |__Mount Point (Client)__    |__Size__  |
|-------------|---------------------------------|----------------------------|----------|
| cccad1      | /data                           | /mnt/data/cccad1           | 450GB    |
| cccad3      | /home (RAID6)                   | /mnt/data/cccad3           | 2.7TB    |
| cccad3      | /scratch (RAID0)                | /mnt/data/cccad3_scratch   | 2.7TB    |
| cccad4      | /home                           | /mnt/data/cccad4           | 3.6TB    |
| ccnas       | /share/MD0_DATA  (RAID0)        | /mnt/ccnas                 | 1.8TB    |
| ccnas2      | /export/vol/bdp  (RAID6)        | /mnt/ccnas2/bdp            | 40TB     |
| ccnas2      | /export/vol/tdp  (RAID6)        | /mnt/ccnas2/tdp            | 25TB     |

All these partitions are available to use. Please note some partitions do not have data replications and you need to back up your own data. 

Also, tdp on ccnas2 only provides temporary storage. Any data on that partition is cleared every 3 months.