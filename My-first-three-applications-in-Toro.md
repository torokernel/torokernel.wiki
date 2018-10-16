# Introduction #
We presents how to compile and run three applications in Toro. These are simple examples that show a particular functionality of the kernel. We begin with the classic **Hello World** example, and then, we continue by showing more advanced functionalities like Networking and Filesystem. We encourage to start with the first one and then continue with the next one and so on. Let's install first the minimal set of tools to compile and run Toro.

## Windows Users ##
On Windows, examples can be compiled by using **Lazarus IDE** . To install It, please follow the wiki [here](https://github.com/MatiasVara/torokernel/wiki/How-to-get-a-Crosscompiler-of-Freepascal-for-a-Windows-host-and-Linux-target). Once installed, you need to install **QEMU** to run the examples. This can be downloaded from [here](https://qemu.weilnetz.de/w64/). 

## Linux Users ##
On Linux, you need first to install Lazarus by doing:

`apt-get install lazarus`

To run the example, you need to install KVM so let's install it by doing:

`sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils virtinst`

We are ready to go through the examples. 

# Hello World Example #
We are about to compile and run our first example in Toro. This is a simple application that prints **HelloWorld** in the screen. This application is compiled together with the kernel. After the kernel is loaded and initialized, the user application is executed. In our example, this application just prints something to the screen. To start, first clone the code of torokernel by doing:

`git clone https://github.com/MatiasVara/torokernel.git`

## Windows Users ##
From Lazarus, open the project `ToroHello.lpi` which is located in `torokernel/examples/ToroHello.lpi`. This is a simple example that only prints something in the screen, however, it is enough to show how compilation and running work. To compile `ToroHello.pas` once opened it, you only need to go to _Run > Compile_ or just pressing **CTRL+F9**. If everything works well we will get the following screen: 

[[images/compilation.PNG]]    

If it fails, it would be necessary to use the whole path of the tools to compile correctly. Please go to _Project > Project Options_, and then select _Compiler Commands_. There, complete the path of _fpc_ and _build.exe_ command with the full path. Note that build.exe will be generated in _Execute before_, and it should be located in _torokernel/builder_ directory.   

To run the example in Lazarus, you have to check the box _On run project execute Run File command instruction_ which is located in _Run > Configure Build and Run File_. If everything is correctly set up, we can run the application by pressing **F9** or going to _Project > Run_. We will get the following screen:

[[images/qemufromlazarus.PNG]]

#### Note ####
If Lazarus fails to execute QEMU, please set up the full path of QEMU. This can be done by going to _Run > Configure Build and Run File_. And then, in Run tab, edit the _Run command_ by setting up the full path. For example, if QEMU is located in _Program Files_, the path will result:

`{%RunCommand "C:\Program Files\qemu\qemu-system-x86_64.exe" -m 512 -smp 2 -drive format=raw,file=ToroHello.img}


## Linux Users ##
In Linux, we have to first compile the **builder**. To do this, go to `torokernel/builder/` and executes:

`fpc build.pas`

If compilation has been successful, a binary named **build** has been generated. 
Now we can just go to  `torokernel/builder/` and run:

`chmod +x CloudIt.sh`

`./CloudIt.sh ToroHello`

This compiles ToroHello and then creates a guest in KVM with the corresponding image. The script set up the console by using vnc at port 590x of host. If there is only one guest the port will be 5900. If compilation successes, the script returns a serial connection to the guest as is shown in the follow:

`Domain installation still in progress. Waiting for installation to complete.
Connected to domain ToroHello
Escape character is ^]
26/06/2017-21:56:18 CPU0 Thread#0 Initialization of debugging console.`

To escape from the serial console press `^]`.

If you face the issue `could not open disk image : Permission denied`, edit `/etc/libvirt/qemu.conf` and uncomment user/group to work as `root`, then restart libvirtd by doing `systemctl restart libvirtd` . For more details see https://github.com/jedi4ever/veewee/issues/996.

If you want to  make the **VNC** to listen in all interfaces, edit `/etc/libvirt/qemu.conf`, uncomment `vnc_listen = "0.0.0.0"` and then restart libvirtd. This makes possible to get the guest's console from a remote host by using the ip of the host:

[[images/vncviewer.PNG]]   

# Hello World Microservice Example #
In the next example, we focus on the the use of Networking in Toro.  This example  is very similar to the **Hello World** example but this time Toro will send it over the Network by using sockets. We first need to configure the access to the network. This mechanism varies from Windows to Linux. 

## Windows Users ##
To run the examples that use networking we need first to install a **TAP vpn** device and name it **TAP2**. To do so, download **openvpn** from [here](http://swupdate.openvpn.net/privatetunnel/client/privatetunnel-win-2.8.exe). After installed, it is need to set up the adapter properties as follows:

[[images/ip-config.png]]   

This configures the host IP as `192.100.200.10`. The IP of Toro VM is static to `192.100.200.100`. It could be possible that the Firewall blocks the ICMP packets to host. In that case, it is needed to disable the Firewall to make the example works.

Once everything is installed, go to Lazarus and open the project `ToroHelloWorldMicroservice.lpi` which is located in `torokernel/examples`.  To compile `ToroHelloWorldMicroservice.pas` once opened it, you only need to go to _Run > Compile_ or just pressing **CTRL+F9**. To run the example in Lazarus, you have to check the box _On run project execute Run File command instruction_ which is located in _Run > Configure Build and Run File_. If everything is correctly set up, we can run the application by pressing **F9** or going to _Project > Run_.

To check that Toro is alive you can open your web-browser and go to http://192.100.200.100:8080. You will get something like:

[[images/qemuwebmicro.PNG]]   

## Linux Users ##
In Linux, you just need to execute the following command in `torokernel/examples`: 

`virsh net-create toro-kvm-network.xml`

This command creates a network named `toronetwork` and a bridge named `toro-bridge`. This command is not persistent so it must be executed after each reboot. After doing this, go to directory `torokernel/examples/`and call CloudIt with the following parameters::

`./CloudIt.sh ToroHelloWorldMicroservice`

You can check that everything is working by accessing to http://192.100.200.100:8080/. 
You can also use qemu and create the bridge manually. To do this, first create a bridge named br0 by doing: 

`sudo brctl addbr br0`

Then, edit /etc/qemu-ifup and modify the line switch `switch=br0`. To finish, create the tap device and enable it by doing:    

`sudo tunctl -b`

`brctl addif br0 tap0`

`ifconfig br0 192.100.200.1 netmask 255.255.255.0 up` 

`sudo sh /etc/qemu-ifup tap0`

You can now call qemu by doing:

`qemu-system-x86_64 -m 256 -smp 1 -drive format=raw,file=ToroHelloWorldMicroservice.img -net nic,model=virtio -net tap,ifname=tap0`

# Simple WebServer Example #
In this example, we are going to learn how to use a Filesystem in Toro. The example is a web server that reads a file named `index.html` and sends it each time a client request it. The file `index.html` is located in `torokernel/examples/ToroFiles`.

## Windows Users ##
In Windows, the easier filesystem to use is FAT. It also possible to use Ext2 but we leave it for later. For the moment, Toro can only read from FAT. We are going to slightly modify the example to make it use FAT. 
First, you need to open the project `TorowithFileSystem.lpi` which is located in `torokernel/examples`. Go to line 42 and replace `-drive format=raw,file=ToroFiles.img` by `-drive file=fat:rw:ToroFiles`. This tells QEMU to mount the directory `torokernel/examples/ToroFiles` as a FAT file system. 
Second, comment line 55 and uncomment line 56. It should look like:

`//  Ext2 in '..\rtl\drivers\Ext2.pas',`
`     Fat in '..\rtl\drivers\Fat.pas',`   

Third, comment line 145 and uncomment 146, it should look like:

`  //SysMount('ext2','ATA0',5);`
`  SysMount('fat','ATA0',6);`  

By doing this, we tell QEMU to mount the directory `torokernel/examples/ToroFiles` to the  Guest. This way Toro can access the files as a FAT partition. Finally, compile and run the example. If you try to browse to the guest you will get the content of the file index.html which is located in `torokernel/examples/ToroFiles/web`. If everything went well you will get the following output in QEMU. 

[[images/qemutorowithfs.PNG]]   

### Ext2 image in Windows ###
If you want to use an Ext2 Filesystem in Windows, you need to modify the example accordingly. For example, you have to revert the the changes we did in the previous section. To easy the creation and population of Ext2 images,, the repository provides the script __Populate.ToroFiles.cmd_. This script is based on _genext2fs_ which is a tool that enables to create an Ext2 image and to populate it. To illustrate the use of _Populate.ToroFiles.cmd_, we first create a directory named _ToroFiles_ in `torokernel/examples/` which contains the following files:

`./web`

`./web/index.html`

Then, we invoke the script _Populate.ToroFiles.cmd_ that creates an Ext2 image and populates it with the _ToroFiles_ directory. This script generates a 8MB image named _ToroFiles.img_ that contains the files in the directory _ToroFiles_. 


## Linux Users ##
In Linux, things are easier than in Windows. The easier filesystem to use is Ext2. Toro repository provides an Ext2 image named `ToroFiles.img` which is located in `torokernel/examples`. This image contains the `index.html` that is located in `/web/`.  Toro Ext2 driver allows both writing and reading operations. To run the example, invoke CloudIt with the following parameters:

`./CloudIt.sh TorowithFileSystem`

#### Port forwarding ####
It could interesting to connect to the guest from outside, for example, to expose the Toro guest to internet. To do this, we base on nat forwarding which allows to redirect traffic from host's ports to guest's ports. You can find more information in http://wiki.libvirt.org/page/Networking#Forwarding_Incoming_Connections and in https://jamielinux.com/docs/libvirt-networking-handbook/nat-based-network.html. 
To ease the set up of port forwarding, we provide the file `examples/hook-qemu`. This is an script that will run when the guest **TorowithFileSystem** is started and it forwards the port 80 of host to port 80 of guest. This script can be edited and extended to other guests. To install it, execute this in `examples/` directory.     
    
`cp hook-qemu /etc/libvirt/hooks/qemu`

`chmod +x /etc/libvirt/hooks/qemu`

Then, restart the service by doing `service libvirtd restart` and start the guest.
