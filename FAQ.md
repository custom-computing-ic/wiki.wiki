#### _maxdebug fails with 'Kernel <kernelName> not found'_

You should ensure that the kernel string identifier used to instantiate the kernel you are trying to debug (in the manager code) matches the kernel name you are passing to maxdebug.

In your manager:
```
KernelBlock k = addKernel(
            new MyKernel(makeKernelParameters("KernelStringIdentifier")...
```

When calling maxdebug:

```
maxdebug -k KernelStringIdentifier  (... other options)
```

#### _I can't run simulation builds_ 

Check the following:

1. you have copied the correct configuration into your ~/.bashrc or ~/.cshrc
2. you are using the correct shell (bash or cshell, depending on which file you set up)
3. you are on the correct machine (either cccad* or maxstation*)
4. if MaxIDE is not starting, ensure you enabled X forwarding (the -X flag)

#### _I can't run hardware builds_ 

Check:

1. All of the above
2. You have copied the aurora license to your ~/.Xilinx directory
3. The license server is up and running (see below)
4. There are licenses available

__Note__ It is possible that the license server goes down. If this is the case you will not see any sane output from the lmutil tools. You should contact us if this the case, so we can ask CSG to reboot the machine.

#### X2GO No display window despite of successful connection?

Check:
1. Whether XQuartz is installed if you use MacOS
2. Whether you exceed your quota of files or disk space on the jump server. Checkout this link for help https://www.imperial.ac.uk/computing/people/csg/guides/file-storage/quota/. 