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