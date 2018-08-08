# Introduction

In this document, we present how to get a Freepascal crosscompiler from Windows to Linux. We also explain how to install Lazarus and makes use the new installation. By doing so, you'll get a Lazarus installation that allows you to compiler both for Windows and Linux.  

# Steps

First, download **fpcupdeluxe** from https://github.com/newpascal/fpcupdeluxe/releases/download/v1.6.1g/fpcupdeluxe-x86_64-win64.exe.

Once executed it, you need first to install FPC by selecting x86-64 as CPU and Windows as OS. You can select the location of the installation by clicking on **Set InstallDir** at the top left of the window. In my case, I am installing all the binaries in **c:\fpcupdeluxe2** directory. To start the installation, just click on **FPC only**. 

![fpcupdeluxe1](.\images\fpcupdeluxe1.PNG)



If compilation has been successful, you'll get the following message: 

![fpcupdeluxe2](.\images\fpcupdeluxe2.PNG)



Second, you need to install the cross compiler of FPC for Linux64. You select x86-64 as CPU and Linux as OS. You need to click on FPC Only again to lunch the compilation:

![fpcupdeluxe3-crossfpc](.\images\fpcupdeluxe3-crossfpc.PNG)



During the compilation, you may be asked to download the cross-tools. Answer **Yes** to continue the compilation. 

![fpcupdeluxe4-crossfpc](C:\Users\matias.vara\Desktop\torokernel\torokernel.wiki\images\fpcupdeluxe4-crossfpc.PNG)



If compilation has been successful you'll get a message as in the following figure. 

![fpcupdeluxe5-crossfpc](C:\Users\matias.vara\Desktop\torokernel\torokernel.wiki\images\fpcupdeluxe5-crossfpc.PNG)

The last step is to install only Lazarus. You need to select x86-64 as CPU and Windows as OS. Finally you trigger the compilation by clicking on **Only Lazarus** .

![fpcupdeluxe6-lazarus](C:\Users\matias.vara\Desktop\torokernel\torokernel.wiki\images\fpcupdeluxe6-lazarus.PNG)

If compilation has been successful, you'll find a new Lazarus icon on the Desktop. You must use that icon to lunch the Lazarus for this installation. If you want to make Lazarus uses the crosscompiler you just have to select Linux in the project settings.  


