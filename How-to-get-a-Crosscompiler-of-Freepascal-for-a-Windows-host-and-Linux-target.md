# Introduction
This wiki presents how to cross-compile Freepascal from Windows to Linux by using **Fpcupdeluxe**. Also, it explains how to install Lazarus and make it use the new installation. When you finish this document, you'll get a Lazarus installation that allows you to compile both for Windows and Linux.  

# Steps
First, download **fpcupdeluxe** from [here](https://github.com/newpascal/fpcupdeluxe/releases/download/v1.6.1g/fpcupdeluxe-x86_64-win64.exe). In this tutorial, we use the 1.8.2 version. Once executed it, you need to select in the Basic tab the release 3.2.0. You can select the location of the installation by clicking on **Set InstallDir** at the top left of the window. In this tutorial, we are installing all the binaries in **c:\fpcupdeluxeforToro** directory. To start the installation, just click on **FPC only**. 

[[images/fpcupdeluxe1.PNG]]

If compilation has been successful, you'll get the following message: 

[[images/fpcupdeluxe2.PNG]]

Second, you need to install the cross compiler of FPC for Linux. You go to the **Cross** tab and you select x86-64 as CPU and Linux as OS. You need to click on **Install compiler** to start the compilation:

[[images/fpcupdeluxe3-crossfpc.PNG]]

During the compilation, you may be asked to download the cross-tools. Answer **Yes** to continue the compilation. If compilation has been successful, you'll get a message as in the following figure. 

[[images/fpcupdeluxe5-crossfpc.PNG]]

The last step is to install only Lazarus. You go to the **Basic**  you click on **Only Lazarus**.

[[images/fpcupdeluxe6-lazarus.PNG]]

If compilation has been successful, you'll find a new Lazarus icon on the Desktop. You must use that icon to start the Lazarus that uses this installation. If you want to make Lazarus to cross-compile to Linux you just have to select Linux in the project options.