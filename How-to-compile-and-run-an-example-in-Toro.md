# Introduction #
The objective of this HOWTO is to manage to compile and run the tests examples that come with torokernel. These tests examples are a good starting point with torokernel. They are simple examples that shows some particular functionality of Toro. To start, first clone the code of torokernel by doing: 

`git clone git@github.com:MatiasVara/torokernel.git`

The code of the tests can be found in `torokernel/tests`

## Window Users ##
On Windows, tests can be compiled either by using **Lazarus IDE** or by the **command-line**. The former option is straight and only needs Lazarus. The later needs more work. We explain both ways in the following. We base on Windows 10 for x86-64.  

### Using Lazarus IDE ###
The first step is to download Lazarus IDE (v1.6.2) that contains the **FPC** compiler from [here](http://www.lazarus-ide.org/index.php?page=downloads). Second, you have to use Lazarus to open the project `ToroHello.lpi` which is located in `torokernel/tests/ToroHello.lpi`. This is a simple example that only prints something in the screen, however, it is enough to show how compilation and running work. To compile `ToroHello.pas` once opened it, you only need to go to _Run > Compile_ or just pressing **CTRL+F9**. If everything works well we will get the following screen: 

[[images/compilation.PNG]]    

If it fails, it would be necessary to use the whole path of the tools to compile correctly. Please go to _Project > Project Options_, and then select _Compiler Commands_. There, complete the path of _fpc_ and _build.exe_ command with the full path. Note that build.exe will be generated in _Execute before_, and it should be located in _torokernel/tests_ directory.   

Finally, to run ToroHello.pas, it is needed to first install **QEMU**. This can be downloaded from [here](https://qemu.weilnetz.de/w64/). In Lazarus, before RUN, we have to check the box _On run project execute Run File command instruction_ which is located in _Run > Configure Build and Run File_. If everything is correctly set up, we can run the application by pressing **F9** or going to _Project > Run_. We will get the following screen:

[[images/qemufromlazarus.PNG]]

#### Note ####
If Lazarus fails to execute QEMU, please set up the full path of QEMU. This can be done by going to _Run > Configure Build and Run File_. And then, in Run tab, edit the _Run command_ by setting up the full path. For example, if QEMU is located in _Program Files_, the path will result:

`{%RunCommand "C:\Program Files\qemu\qemu-system-x86_64.exe" -m 512 -smp 2 -drive format=raw,file=ToroHello.img}`       

The procedure presented below can be applied for all the projects in tests. 

#### Note for network examples ####
The projects _ToroPing.lpi_ and _ToroHttp.lpi_ presents the use of the Toro stack tcp. To run these examples, it is need to first install a **TAP vpn** device and name it **TAP2**. To do so, download **openvpn** from [here](http://swupdate.openvpn.net/privatetunnel/client/privatetunnel-win-2.8.exe). After installed, it is need to set up the adapter properties as follows:

[[images/ip-config.png]]   

This configures the host IP as `192.100.200.10`. The IP of Toro VM is static to `192.100.200.100`. For the example ToroPing.lpi, it could be possible that the Firewall blocks the ICMP packets to host. In that case, it is needed to disable the Firewall to make the example works. 

#### Note for Filesystem examples ####
The project _TorowithFileSystem.pas_ illustrates the use of the **Toro Virtual Filesystem**. It is a http server that read the index.html from a ext2 filesystem when it is requested by a client. The example is based on an Ext2 image named _ToroFiles.img_ that can be found in the test directory. This image contains a file named _index.html_ which is used as the main page for a web server. 

To easy the creation and population of Ext2 images on Windows 10, the repository provides a compiled version of _genext2fs_. This tool enables to create an ext2 image and to populate it.

To illustrate the use of _genext2fs_, we first create a directory named _ToroFiles_ which contains:
./web
./web/index.html
Then, we use _genext2fs_ to create an ext2 image and we populate it with the _ToroFiles_ directory. Note that program must be executed inside the directory ToroFiles:
   
`../genext2fs.exe -v -d ../ToroFiles -b 8192 ../ToroFiles.img` 

The command generates a 8MB image named _ToroFiles.img_ that contains the files in the directory _ToroFiles_. To check if the files are correctly set up, we can compile and run the project _TorowithFileSystem.pas_ and access to 192.100.200.100 from a web browser. If everything went well, it should show the content of index.html previously generated. 


    

### Using command line ###
In windows, we base on **Git Bash for Windows** to compile torokernel examples from the command line. First step is to get Git Bash for Windows from [here](https://git-for-windows.github.io/). Then, it is need to download **FPC** ([here](ftp://freepascal.dfmk.hu/pub/lazarus/releases/Lazarus%20Windows%2064%20bits/Lazarus%201.6.2/) you can download the fpc that is included into Lazarus) and **QEMU** (https://qemu.weilnetz.de/w64/). Once everything is installed, we have to first compile **Build**. To do so, we do **Make** in `torokernel/tests` directory. Finally, to compile and run the examples we base on _CloudIt.sh_. For example, to compile and run _ToroHello.pas_, we do:

`./CloudIt.sh ToroHello`

This will compiles ToroHello.pas, and then execute QEMU VM which will run the example. This procedure is the same for the others examples.   

## Linux Users ##
_TODO_