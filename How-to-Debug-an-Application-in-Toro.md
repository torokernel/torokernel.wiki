## Introduction 

## Compiling the kernel with debug information 
In order to track exceptions, the application and the kernel can be compiled with debug symbols. This allows to get a back-trace if an exception happens. To enable this, we have to compile the kernel and the application with debug symbols. To do this, set the following checkbox from Lazarus: 

[[images/debugconfig.png]] 

Then, edit Toro.inc and define the symbol DebugCrash by uncommenting the line:

``{$DEFINE DebugCrash}`` 


## Enabling the debug output by using the serial console


## Debug by using GDB on QEMU
 

