## Setup Raspberry Pi

* Update Raspberry Pi
    - Let's update the pi just for good measures. Run the following from a terminal window
    - Configure ssl
    - Configure VNC
    - **sudo apt-get update**
    - **sudo apt-get upgrade**
* Install .Net Core Pre-requisites
    - ```console
      pi@raspberrypi sudo apt-get install htop wpasupplicant libunwind8 libunwind8-dev gettext libicu-dev liblttng-ust-dev 
      libcurl4-openssl-dev libssl-dev uuid-dev
      ```
* Install .Net 2.1 sdk
    - create a dotnet directory in opt to house your dotnet core installation
    - ```console
      pi@raspberrypi mkdir /opt/dotnet
      ```
    - Download the arm sdk. On your Pi, go to https://www.microsoft.com/net/download/linux and download the arm32-sdk bits
    - Locate your the file you just downloaded (dotnet-sdk-2.1.300-linux-arm.tar.gz) and run the following command to unpackage the tar
    - ```console
      pi@raspberrypi sudo tar -xvf dotnet-sdk-2.1.300-linux-arm.tar.gz -C /opt/dotnet
      ```
    - Create a symbolic link so you can run "dotnet -command" from anywhere on your terminal
    - ```console
      pi@raspberrypi sudo ln -s /opt/dotnet/dotnet /usr/local/bin
      ```
    - Check to see if your installation worked by running the following commands -
      ```console
      pi@raspberrypi dotnet --info
      ```
    - Additionally, if you get some errors running dotnet commands, you can check if you are missing any pre-requisites
    - ```console
      pi@raspberrypi cd /opt/dotnet/
      pi@raspberrypi ldd dotnet
      ```
    - Any object that is not found means the dependency needs to be installed likely using apt-get
    - Run this command to further check for missing dependencies and be very sure you're not missing anything
    - ```console
      pi@raspberrypi cd /opt/dotnet/
      Pi@raspberrypi ldd *.so
      pi@raspberrypi ldd *.so|grep -i "not found"
      ```

## Thank You's
* Many thanks to the people who created the following resources as they were invaluable in figuring this out.
    - Guy, Robot: https://www.youtube.com/watch?v=vPOS8eDtbzY&t=846s
    - Jeremy Morgan: https://www.youtube.com/watch?v=I6jcMTyugIk
    - Scott Hanselman: https://www.hanselman.com/blog/BuildingRunningAndTestingNETCoreAndASPNETCore21InDockerOnARaspberryPiARM32.aspx

## Additional Resources
* https://www.microsoft.com/net/download/
    






