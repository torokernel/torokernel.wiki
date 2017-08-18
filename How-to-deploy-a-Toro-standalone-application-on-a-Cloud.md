## Introduction ##
This wiki presents the minimal installation on a Ubuntu Xenia to run a Toro standalone-application as a KVM guest. The proposed workflow supposes you are generating the toro image in other host and then copying the generating image to a host. In this procedure, the host is in a Scaleway cloud. The objective of this tutorial is to run a Toro example as a KVM guest and make it public on internet.     

## Configuring a Ubuntu Xenia to run a Toro example ##   
To configure the host, follow the next steps:
1. Clone the Toro repo which contains the needed scripts to setup the host.
2. Run _torokernel/tests/SetupCloudGuest.sh_. This installs KVM and other needed tools.
3. Download the image to run the guest and put it in _torokernel/tests/_. You may download _TorowithFileSystem.img_ from [here](https://sourceforge.net/projects/toro/files/ToroKernelImages/TorowithFileSystem.img/download).
4. Finally, run:

`./CloudIt.sh TorowithFileSystem onlykvm`
 
If everything went well, you will get the console of the guest by connecting to host to port 5900 of host. In addition, the host will forward the traffic to port 80 to guest. You can try the example TorowithFileSystem by opening the browser to the IP of host.     

NOTE: The toro-bridge used for networking is not persistent after reboot. So if you have already done all the steps, before to run the step number four, you have to create the bridge again by running: 

`virsh net-create toro-kvm-network.xml`

and then using CloudIt again.