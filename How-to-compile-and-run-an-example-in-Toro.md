# Introduction #
The objective of this HOWTO is to manage to compile and run the tests examples that come with torokernel. These tests examples are a good starting point with torokernel. They are simple examples that shows some particular functionality of Toro. To start, first clone the code of torokernel by doing: 

`git clone git@github.com:MatiasVara/torokernel.git`

The code of the tests can be found in `torokernel/tests`

## Window Users ##
On Windows, tests can be compile either by using **Lazarus IDE** or by the **command-line**. The former option is straight and only needs to install Lazarus. The later needs a bit more work. We explain both ways in the following. We base on Windows 10 for x86-64.  

### Using Lazarus IDE ###
The first step is to download Lazarus IDE (v1.6.2) that contains the **FPC** compiler from [here](http://www.lazarus-ide.org/index.php?page=downloads). Second, you have to use Lazarus to open the project `ToroHello.lpi` which is located in `torokernel/tests/ToroHello.lpi`. This is a simple example that only prints something in the screen, however, it is enough to show how compilation and running works. To compile `ToroHello.pas`, you only need to go to _Run > Compile_ or just pressing **CTRL+F9**. If everything works well we will get the following screen: 

![](https://1.bp.blogspot.com/-k5p7ajIsjMM/WKi43HVpqNI/AAAAAAAAAZY/6aOkSL8yudsq19Zd6RKSEU60no09ig6ngCLcB/s1600/compilation.PNG)    

If it fails, it would be necessary to use the whole path of the tools to compile correctly. Please go to _Project > Project Options_, and then select _Compiler Commands_. There, complete the path of _fpc_ and _build.exe_ command with the full path. Note that build.exe will be generated in _Execute before_, and it should be located in _torokernel/tests_ directory.   

Finally, to run ToroHello.pas, it is needed to first install **QEMU**. This can be downloaded from [here](https://qemu.weilnetz.de/w64/). In Lazarus, before RUN, we have to check the box _On run project execute Run File command instruction_ which is located in _Run > Configure Build and Run File_. If everything is correctly set up, we can run the application by pressing **F9** or going to _Project > Run_. We will get the following screen:

![](https://3.bp.blogspot.com/-HI4aeQB3gck/WKi441rlN2I/AAAAAAAAAZc/EqwEqq7YHS0k5aWmgEZcy-bJ3Z723EJ3gCLcB/s1600/qemufromlazarus.PNG)

#### Note #### 
If Lazarus fails to execute QEMU, please set up the full path of QEMU. This can be done by going to _Run > Configure Build and Run File_. And then, in Run tab, edit the _Run command_ by setting up the full path.   

The procedure presented below can be applied for all the projects in tests. 

#### Note for network examples ####
The projects ToroPing.lpi and ToroHttp.lpi show the use of the Toro tcp-stack. To run these examples, it is need to first install a TAP vpn device and name it **TAP2**. To do so, download openvpn from [here](http://swupdate.openvpn.net/privatetunnel/client/privatetunnel-win-2.8.exe). After installed, it is need to set up the following   

### Using command line ###
In windows, we base on Git Bash for Windows to compile torokernel examples from command line. First step is to get Git Bash for Windows from [here](https://git-for-windows.github.io/). Then, it is need to download FPC 3.0.0 and QEMU. Once everything is installed, we have to first compile build. To do so, we do **Make** in `torokernel/tests` directory. Finally, to compile and run the examples we base on CloudIt.sh. For example, to compile and run ToroHello.pas, we do:

`./CloudIt.sh ToroHello`  

## Linux Users ##
_TODO_