# Process to add the self-signed certificate to a nginx reverse proxy

In the directory:
```
/var/lib/unifi
```

Do:
```
sudo keytool -list -v -keystore keystore
```
When it asks for password, just press enter.

You should then see the self-signed certificate for the unifi controller:
```
Keystore type: JKS
Keystore provider: SUN

Your keystore contains 1 entry

Alias name: unifi
```

Now let's extract and convert:

Extraction:
```
sudo keytool -export -keystore keystore -alias unifi -file cert.cer
```

Then we convert it to *.pem:
```
sudo openssl x509 -inform der -in cert.cer -out unifi.pem
```

Once that is done, the unifi.pem file needs to be uploaded to the nginx reverse proxy in the following location
```
/etc/nginx/ssl/
```
and the following needs to be added to the nginx configuration:
```
ssl_trusted_certificate /etc/nginx/ssl/default/unifi.pem;
```


Sample config:
```
server {

        server_name unifi.example.com;



        location /wss/ {
                proxy_pass https://unifiIP:8443;
                proxy_http_version 1.1;
                proxy_buffering off;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "Upgrade";
                proxy_read_timeout 86400;
        }

        location / {
                proxy_pass https://unifiIP:8443/; # The Unifi Controller Port
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_trusted_certificate /etc/nginx/ssl/unifi.pem;
    ssl_certificate /etc/letsencrypt/live/bin.ubin.xyz/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/bin.ubin.xyz/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = unifi.example.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80;
        listen [::]:80;

        server_name unifi.example.com;
    return 404; # managed by Certbot


}
```