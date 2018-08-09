## Configure NGINX for Raspberry Pi

All commands and walk through take from the [Dephace YouTube Channel](https://www.youtube.com/watch?v=wmz5YS6ikCI). None of the work is originally mine.

When running a website on the Raspberry Pi you will want to use a server in front of your application - on the Pi this is going to Apache or NGINX. Following are instructions for setting up NGINX on your Pi.

**var/www/** is where you will want to host your apps from - similar to an IIS **Sites** folder.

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
    - Copy existing default configuration with following command
    - ```console
      pi@raspberrypi sudo cp /etc/nginx/sites-available/default  /etc/nginx/sites-available/websitename
      ```
    - Update nginx site file for your website
        - Femove the default server sections.Update the **"listen 80 default_server"** to **"listen 80"**
        - Change the root directory from **"/var/www/html"** to **"root /var/www/websitename/"**
        - Update the server name to be the name of the name of your site **"server_name websitename"** as 
opposed to **"_"**
        - Uncomment out **"location ~ /\.ht {...}"**

6. **Update nginx conf file**
    - Fix potential [hash bucket memory issue](https://discourse.roots.io/t/nginx-error-server-name-hash-bucket-size-exceeded/7905). It appears that if you have a series of long URLs on your Pi you can exceed the maximum allowable urls length. This helps solve that potential issue.
    - Open up **/etc/nginx/nginx.conf** and uncomment **"server_names_hash_bucket_size 64;"**
7. **Test no syntax errors in NGINX files**
    - ```console
      pi@raspberrypi sudo nginx -t
      ```
7. **Restart NGINX to enable changes**
    - ```console
      pi@raspberrypi sudo systemctl restart nginx
      ```
8. **Pi Networking**
    - Host File
        - Edit Interfaces
        - Update address, netmask, broadcast, gateway
        - Restart networking
9. **Home Router Config**

10. **Domain Hosting Service**
    - Purchase domain name
    - Config A Record with IP address
11. **Enable Server Block**
    - symbolic link
    - restart nginx
12. **Test by Creating Another Site**
    - Redo steps 2-5, 10 and reset server
