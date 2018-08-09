## Configure NGINX for Raspberry Pi

All commands and walk through take from the [Dephace YouTube Channel](https://www.youtube.com/watch?v=wmz5YS6ikCI). None of the work is originally mine.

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
      pi@raspberrypi sudo chown -R pi:pi websitename/
      ```
4. **Create simple index.html file and save it to the var/wwwroot/websitename root**
    - ```html
      <html>
      <head>
            <title>Welcome to website name</title>
      </head>
      <body>
             <h1>This is jsut a test page</h1>
      </body>
      </html>
      ```
5. **Create a website config file**
    - ```console
      pi@raspberrypi sudo cp /etc/nginx/sites-available/default  /etc/nginx/sites-available/websitename
      ```
    - Update nginx site file for your website
    - remove the default server sections - they should now read **listen 80;
    - change the root directory to your **root /var/www/websitename/**
    - updateh the server name to be your **server_name websitename**
6. **Update nginx conf file**
7. ** **