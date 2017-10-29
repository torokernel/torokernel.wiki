## Introduction 

## Compiling the kernel with debug information 
In order to track exceptions, the kernel and the application can be compiled with debug symbols. This allows to get a back-trace if an exception happens. To do this, first set the following checkbox in Lazarus: 

[[images/debugconfig.png]] 

Then, edit Toro.inc and define the symbol DebugCrash by uncommenting the line:

``{$DEFINE DebugCrash}`` 

To see the backtrace working, compile the example ToroException.pas. If everything is correctly compiled, we get the following message: 

[[images/debugscreen.png]] 

Together with the exception crash we get the backtrace pointing the line that made the exception. 

## Enabling the Debug Output by using the Serial Console
Toro relies on the serial console to output debug information. The file Toro.inc contains the symbols that can be enabled to produce debug information. Before to enable any of this symbols, we have first to enable the symbol `{$DEFINE DEBUG}` 
to the serial console. After doing this, we have to configure QEMU to redirect the serial console to a file. To do this, we add the following line to the line that invoke QEMU:

``-serial file:torodebug.txt``

By doing this, we get in the file torodebug.txt the output from the serial console. For example, a typical output may be:

``22/10/2017-10:37:33 CPU0 Thread#0 Initialization of debugging console.
22/10/2017-10:37:33 CPU0 Thread#0 Crash dumping is Enabled
18/08/2017-09:27:54 CPU0 Thread#272039544 DedicateNetwork: dedicating on CPU0
18/08/2017-09:27:54 CPU0 Thread#272039544 DedicateNetwork: New Driver dedicated to CPU#0
18/08/2017-09:27:55 CPU0 Thread#272039544 SysRegisterNetworkService: Thread 270772872, Handler: 0x000000000041E240
18/08/2017-09:27:55 CPU0 Thread#270772872 SysSocket: New Socket Type 2, Buffer Sender: 0
18/08/2017-09:27:55 CPU0 Thread#270772872 SysSocketListen: Socket listening at Local Port: 80, Buffer Sender: 0x0000000000000000, QueueLen: 50
18/08/2017-09:27:55 CPU0 Thread#270772872 DoNetworkService: DoInit in Handler: 0x000000000041E240``    

## Debug by using GDB on QEMU
TODO