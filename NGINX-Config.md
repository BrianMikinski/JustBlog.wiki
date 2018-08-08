## Configure NGINX for Raspberry Pi

1. **Install NGINX**
    - ```console
      pi@raspberrypi sudo apt-get install nginx
      ```
2. **Create web directory**
    - ```console
      pi@raspberrypi sudo mkdir -p websitename/html
      ```
3. **Grant Pi Access to Directory**
    - ```console
      pi@raspberrypi sudo chown -R pi:pi brianmikinski.io/
      ```
