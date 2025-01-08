1. Ensure there is an A record for your MX server domain name. 

2. Ensure there is a certificate for your domain name and the MX subdomain

3. The symlink /var/qmail/control/servercert.pem needed to be redirected to point to the certificate for the MX domain in the folder /home/kloxo/ssl

4. Check that Spamdyke is activated as I think it handles some of the tls/ssl processing - I need to test this but for the time being assume that spamdyke needs to be on.