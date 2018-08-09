## Setup Raspberry Pi

1. **Update Raspberry Pi**
    - Let's update the pi just for good measures. Run the following from a terminal window -
    - ```console
      pi@raspberrypi sudo apt-get update**
      ```
    - ```console
      pi@raspberrypi sudo apt-get upgrade**
      ```
    - Configure SSH (if you want to be able to login to your pi remotely - **coming soon**)
    - Configure VNC (configure VNC to remote desktop into your pi - **coming soon**)
    - Check your nodejs version. I found that *dotnet build* would not work for templates that needed node (angular, react, etc) because my node version was outdated
    - ```console
      pi@raspberrypi sudo nodejs -v
      ```
    - Ideally our previous **sudo apt-get upgrade** command would have updated node for us but I found this to not be the case. My pi kept picking up legacy versions of nodejs. If you have a 4.xx version of node I suggest you upgrade using the following [stack overflow post](https://stackoverflow.com/questions/48359107/unable-to-update-nodejs-and-npm-on-raspbian-raspberry-pi-3).
2. **Install .Net Core Pre-requisites**
    - I've seen posts where people installed .Net Core on their pi with any of the following requirements but my pi has always needed most of these to be installed.
    - ```console
      pi@raspberrypi sudo apt-get install htop wpasupplicant libunwind8 libunwind8-dev gettext libicu-dev liblttng-ust-dev 
      libcurl4-openssl-dev libssl-dev uuid-dev
      ```
3. **Install .Net 2.1 sdk**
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
4. SQLite Setup
    - Install SQLite on your raspberry pi
    - ```console
      pi@raspberrypi sudo apt install sqlite
      ```
5. Visual Studio Code Setup
    - Coming soon

## Thank You's
* Thanks to the following people whose previous work helped me piece this all together
    - Guy, Robot
        - https://www.youtube.com/watch?v=vPOS8eDtbzY&t=846s
    - Jeremy Morgan
        - https://www.youtube.com/watch?v=I6jcMTyugIk
    - Scott Hanselman:
        - https://www.hanselman.com/blog/BuildingRunningAndTestingNETCoreAndASPNETCore21InDockerOnARaspberryPiARM32.aspx
        - https://www.hanselman.com/blog/BuildingVisualStudioCodeOnARaspberryPi3.aspx
    - Dave the Engineer 👍 
        - https://blogs.msdn.microsoft.com/david/2017/07/20/setting_up_raspian_and_dotnet_core_2_0_on_a_raspberry_pi/
    - Digital Ocean
        - https://www.youtube.com/watch?v=Jsmeh7q9Qv4
    - Gamefromscratch
        - https://www.youtube.com/watch?v=B-v58Yf07RE

## Additional Resources
* https://www.microsoft.com/net/download/
    






