1. Enter configuration mode.
```
configure
```
2. Configure the dynamic DNS hostname.
```
set service dns dynamic interface eth0 service custom-cloudflare host-name <subdomain.domain.com>
```
3. Define the dynamic DNS credentials.
```
set service dns dynamic interface eth0 service custom-cloudflare login <user@domain.com>
set service dns dynamic interface eth0 service custom-cloudflare password <cloudflare-api-key>
```
	
NOTE: The Cloudflare API key is used as the password. This key can be found in your Cloudflare profile.

4. Define the dynamic DNS protocol.
```
set service dns dynamic interface eth0 service custom-cloudflare protocol cloudflare
```
5. Specify a domain name for the Cloudflare zone.
```
set service dns dynamic interface eth0 service custom-cloudflare options zone=domain.com
```
	
NOTE: If a subdomain is set, it must also exist in the Cloudflare portal. The command above will only update an existing domain.

6. Commit the changes and save the configuration.
```
commit ; save
```

You can verify the status and force an update of the Dynamic DNS service using the commands below:
```
show dns dynamic status
update dns dynamic interface <interface-name>
```