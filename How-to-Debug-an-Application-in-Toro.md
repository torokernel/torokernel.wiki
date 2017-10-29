## Introduction 
In this section, we present three methods to debug the kernel and the user application. We first present how to add debug symbols during the compilation. Then, we present debug serial console which is main mechanism to get debug information during runtime. We finish this section by showing how to use GDB together with QEMU thus allowing to run the kernel step by step and set breakpoints.    

## Compiling the Kernel with Debug Information 
In order to track exceptions, the kernel and the application can be compiled with debug symbols. This allows to get a backtrace if an exception happens. To do this, first set the following checkbox in Lazarus: 

[[images/debugconfig.png]] 

Then, edit Toro.inc and define the symbol DebugCrash by uncommenting the line:

``{$DEFINE DebugCrash}`` 

To see the backtrace working, you can compile the example ToroException.pas. If everything runs correctly, we get the following message: 

[[images/debugscreen.png]] 

Together with the exception crash we get the backtrace pointing the line that made the exception. 

## Enable Debug Serial Console
Toro relies on the serial console to output debug information. The file **Toro.inc** contains the symbols that can be enabled to produce debug information. Before to enable any of this symbols, we have to enable the symbol `{$DEFINE DEBUG}` 
which initializes serial console. After doing this, we have to configure QEMU to redirect the serial console to a file. To do this, we add the following to the line that invokes QEMU:

``-serial file:torodebug.txt``

By doing this, we get in the file torodebug.txt the output from the serial console. For example, a typical output may be:

``22/10/2017-10:37:33 CPU0 Thread#0 Initialization of debugging console.``

``22/10/2017-10:37:33 CPU0 Thread#0 Crash dumping is Enabled``

``18/08/2017-09:27:54 CPU0 Thread#272039544 DedicateNetwork: dedicating on CPU0``

``18/08/2017-09:27:54 CPU0 Thread#272039544 DedicateNetwork: New Driver dedicated to CPU#0``

## Debug by using GDB on QEMU
TODO