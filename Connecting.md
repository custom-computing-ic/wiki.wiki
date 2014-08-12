## Linux Servers
   
You should have access to any of our public servers (see AxelCluster
for access and usage policy) from within the departmental network. For example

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
