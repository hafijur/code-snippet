## Nginx Default config

```
server {
    listen 80;
    server_name ab.com www.ab.com; # Change to your domain if needed
    root /var/www/ab/public;
    index index.php index.html index.htm;

    # Set max request body size
    client_max_body_size 100M;  # Adjust the value as needed

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock; # Check your PHP version
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}

```