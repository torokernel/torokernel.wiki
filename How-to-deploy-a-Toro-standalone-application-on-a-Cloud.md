## Introduction ##
This wiki presents the minimal installation on a Ubuntu Xenia to run a Toro standalone-application as a KVM guest. The proposed workflow supposes you are generating the toro image in other host and then copying the generating image to a host. In this procedure, the host is in a Scaleway cloud. The objective of this tutorial is to run a Toro example as a KVM guest and make it public on internet.     

## Configuring a Ubuntu Xenia to run a Toro example ##   
To configure the host, follow the next steps:
1. Clone Toro repo which contains the needed scripts to setup the host.
2. Run _torokernel/tests/SetupCloudGuest.sh_. This installs KVM and other needed tools.
3. Download the image to run the guest. For example, you can download _TorowithFileSystem.img_ from [here](https://sourceforge.net/projects/toro/files/ToroKernelImages/TorowithFileSystem.img/download). The image must be copied to _torokernel/tests_.
4. Finally, run:

`Cloudit.sh TorowithFileSystem onlykvm`
 
If everything went well, you will get the console of the guest by connecting to host to port 5900. Also, you can connect to port 80 of guest by connecting to port 80 of host.