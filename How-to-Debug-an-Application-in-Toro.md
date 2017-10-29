## Introduction 

## Compiling the kernel with debug information 
In order to track exceptions, the kernel and the application can be compiled with debug symbols. This allows to get a back-trace if an exception happens. To do this, first set the following checkbox in Lazarus: 

[[images/debugconfig.png]] 

Then, edit Toro.inc and define the symbol DebugCrash by uncommenting the line:

``{$DEFINE DebugCrash}`` 

To see the backtrace working, compile the example ToroException.pas. If everything is correctly compiled, we get the following message: 

[[images/debugscreen.png]] 

Together with the exception crash we get the backtrace pointing where the exception has happened. 

## Enabling the debug output by using the serial console


## Debug by using GDB on QEMU
 

