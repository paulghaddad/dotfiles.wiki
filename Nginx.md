* [How To Install Nginx on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04)

## Common commands

* Reload without dropping connections: `sudo systemctl reload nginx`
* Ensure the config file has no syntax errors: `sudo nginx -t`

By default, Nginx is configured to start automatically when the server boots.
* To disable this: `sudo systemctl disable nginx`
* To enable this: `sudo systemctl enable nginx`

## Server Blocks

These are synonymous with Apache's virtual hosts and allow you to run multiple websites while encapsulating configuration details.

* Create a new block: 
  1. Create the directory: `sudo mkdir -p /var/www/example.com/html`
  2. Assign ownership: `sudo chown -R $USER:$USER /var/www/example.com/html`
  3. Ensure permissions are correct: `sudo chmod -R 755 /var/www/example.com`
  4. Add your index page: `/var/www/example.com/html/index.html`
  5. Add directives for the server block with its own config file: `/etc/nginx/sites-available/example.com`

Sample config file:

```
server {
        listen 80;
        listen [::]:80;

        root /var/www/example.com/html;
        index index.html index.htm index.nginx-debian.html;

        server_name example.com www.example.com;

        location / {
                try_files $uri $uri/ =404;
        }
}
```

  6. Add a symlink: `sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/`
  7. To avoid a possible hash bucket memory problem that can arise from adding additional server names, it is necessary to adjust a single value in the /etc/nginx/nginx.conf file and uncomment this line: `server_names_hash_bucket_size 64;`.
  8. Ensure there are no syntax errors in the config file: `sudo nginx -t`
  9. Restart nginx: `sudo systemctl restart nginx`

## SSL

* [How To Secure Nginx with Let's Encrypt on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04)

## Resources

* [Understanding Nginx Server and Location Block Selection Algorithms](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms)