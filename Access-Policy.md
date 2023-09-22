Most of our resources are accessible to everyone working with the group but a few are reserved for PhD students and staff.


| __Node__                 | __Access__        | __Usage__                                    |
|--------------------------|-------------------|----------------------------------------------|
|                          |                   |                                              |
| cccad1 - 2                  | None| multi-threaded jobs                          |
| cccad3 - 4                | All | multi-threaded jobs                          |
| cccad5                    | PhDs & staff | multi-threaded jobs                          |
| ccgpu1                    | all               | GPU workload | 
| ccgpu2                    | PhDs & staff      | GPU workload |
| ccgpu3                    | PhDs & staff      | GPU workload |
| ccgpu4                    | PhDs & staff      | GPU workload |
| ccgpu5                    | PhDs & staff      | GPU workload |
| maxnode1~2               | all     | test Maxeler Vectis designs                  |
| maia01                   | all     | test Maxeler Maia designs                    |
| lima01                   | all     | test Maxeler Lima designs             |
| axel0*                   | all     | test GPU designs                             |
| maxstation1 - 2 | all     | develop and test Maxeler designs             |

__Important__

1. Don't run hardware builds on lima01, maia01, maxnode1-2. These machines are specifically allocated for test runs.

2. Don't use cccad5 and ccgpu2-5 if you are not a PhD student or staff at _Imperial College London_

3. Limit the number of used CPU cores to at most 1/2 of the total CPUs on cc machines. If you require more resources, please discuss with the system administrator beforehand. If it is still violated after warning, your process may be terminated, and your account may also be suspended.

4. Limit the number of hardware build processes you run to at most 2 per machine. Each cost table counts as a separate build process. This is necessary because hardware build require a large amount of RAM, up to 24GB per process. If you require more resources, please discuss with the system administrator beforehand.

5. Clean your disk space regularly. Hardware builds require a large amount of disk space up to 10GB per cost table. After the hardware build finishes only the .max file and resource usage information are necessary for experimental results. Please remove all other files, to reduce disk usage.

_We reserve the right to kill any jobs which do not respect these rules._