## Container admin
user: **watzekdi**
pass: **omeka**

## Apache vhost config file (`omeka.conf`)
```
<VirtualHost *:80>
    DocumentRoot /var/www/html
    ServerName localhost
    <Directory /var/www/html>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```


