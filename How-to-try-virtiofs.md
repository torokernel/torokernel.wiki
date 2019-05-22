# Introduction #
This HOWTO explains how to try VirtioFS (https://virtio-fs.gitlab.io/) to share a filesystem between the host and the guest. In this case, the guest is the StaticWebServer example.  

## What is VirtioFS?
Roughly speaking, VirtIOFS is a virtio device that allows to share a directory from the host between multiples VMs. The hypervisor is the server and the guest is the client. To communicate, they base on FUSE. If you want to know more about VirtioFS, please check the bibliography section. 
     
## Compile QEMU with VirtIOFS
First, you need to build virtiofs QEMU by following the tutorial at [here](https://virtio-fs.gitlab.io/howto-qemu.html). You can start with the **Building QEMU** section and then follow the **Running with virtio-fs** section. It may be necessary to install the following dependencies before compilation:

`apt-get install pkg-config glib-2.40 gthread-2.0 libglib2.0-dev libpixman-1-dev libseccomp-dev`

## Compile StaticWebServer example
The StaticWebServer example can be compiled with support for virtiofs. First, you need to edit the script **RunwithVirtioFS.sh** and set up the path to virtiofs QEMU:

`~/qemu-for-virtiofs/build/x86_64-softmmu/qemu-system-x86_64 --enable-kvm -kernel $appbin $qemuparams`

Second, execute fuselib daemon as is explained in **Running with virtio-fs**. Finally, go to **example/StaticWebServer** and execute the script **RunwithVirtioFS.sh**. 
Note that you have to first run **virsh net-create toro-kvm-network.xml** in the **example/** directory to enable networking. You can check that guest is on by pinging it to **192.100.200.100**, or executing **curl http://192.100.200.100/index.html**. The file **index.html** should be stored in the **testdir** directory, which is the directory shared by the libfuse daemon.

[[images/torowithvirtiofs.gif]]
 
## Bibliography
http://ptspts.blogspot.com/2009/11/fuse-protocol-tutorial-for-linux-26.html
https://fossies.org/linux/misc/fuse-3.5.0.tar.xz/fuse-3.5.0/include/fuse_kernel.h
http://man7.org/linux/man-pages/man4/fuse.4.html
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/fuse.h
