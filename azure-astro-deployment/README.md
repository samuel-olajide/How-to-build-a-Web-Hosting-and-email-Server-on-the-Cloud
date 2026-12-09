# Hosting an Astro Website on an Azure Ubuntu VM with Nginx and Cloudflare

## 1. Project Overview

This project documents how I deployed a static website built with Astro to a Microsoft Azure Virtual Machine running Ubuntu 24.04 LTS.

I created the Azure infrastructure, configured the network security rules, installed and tested Apache and Nginx, and deployed the website files to the server.

I initially used Cloudflare Flexible SSL to enable HTTPS. I later improved the setup by installing a Cloudflare Origin Certificate on the VM and changing the SSL mode to Full (strict).

I also restricted direct access to the origin server so that HTTPS connections on port 443 are accepted only from Cloudflare IP addresses.

The project gave me practical experience with Linux server administration, web server configuration, cloud networking, DNS, SSL/TLS and basic server hardening.

## 2. Technologies Used

- Microsoft Azure Virtual Machines
- Ubuntu 24.04 LTS
- Astro
- Nginx
- Apache (initial testing)
- Cloudflare DNS and SSL/TLS
- SSH and SCP
- PowerShell

## 3. Creating the Azure Infrastructure

I started by creating the resources required to host the website on Azure.

### Virtual Network

I created a Virtual Network (VNet) to provide the network environment for the virtual machine.

### Network Security Group

I created a Network Security Group (NSG) to control inbound traffic to the VM.

Initially, I configured the following inbound rules:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH access |
| 80 | TCP | HTTP traffic |
| 443 | TCP | HTTPS traffic |

SSH access was restricted to my public IP address, while HTTP and HTTPS were initially open to the internet.

I later changed these rules as part of the server-hardening work documented in Section 10.

### Virtual Machine

I created an Ubuntu virtual machine with the following specifications:

| Setting | Value |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| VM Size | Standard B2ts v2 |
| vCPUs | 2 |
| RAM | 1 GiB |
| Authentication | SSH public key |

**Screenshot:** [Azure VM overview](./screenshots/azure_vm.png)

**Screenshot:** [Initial network security rules](./screenshots/network_security_rules.png)

## 4. Connecting to the VM

I connected to the Ubuntu server from my Windows computer using SSH.

I used SSH key authentication instead of password authentication.

The private key stayed on my local computer, while the corresponding public key was configured on the VM.

This allowed me to manage the server remotely without exposing a password-based login.

## 5. Building the Astro Website

The website was built locally using Astro.

Before uploading it to Azure, I generated the production files by running:

```bash
npm run build
```

Astro generated the production website files inside the `dist` directory.

Because the website is static, I did not need to run a Node.js application server on the VM. The web server only needed to serve the generated HTML, CSS, JavaScript and other static files.

## 6. Preparing the Web Directory

I created a directory on the VM to hold the website files.

```bash
sudo mkdir -p /var/www/lomolink
sudo chown $USER:$USER /var/www/lomolink
```

I used `/var/www/lomolink` as the website's document root.

## 7. Uploading the Website to Azure

I transferred the generated Astro files from my Windows computer to the Azure VM using SCP.

```powershell
scp -i "PATH_TO_PRIVATE_KEY" -r ./dist/. username@SERVER_PUBLIC_IP:/var/www/lomolink/
```

SCP uses SSH to transfer files securely. I did not need to install or configure a separate FTP server.

After uploading, I checked that the generated website files were directly inside `/var/www/lomolink`.

I also corrected the directory and file permissions:

```bash
sudo find /var/www/lomolink -type d -exec chmod 755 {} \;
sudo find /var/www/lomolink -type f -exec chmod 644 {} \;
```

This ensured that the web server could access the website files and directories.

## 8. Installing and Testing the Web Servers

I initially installed both Apache and Nginx to understand how each web server could serve the static website.

I tested them separately because both were configured to use port 80.

### Apache

I installed Apache using:

```bash
sudo apt install apache2 -y
```

I created a virtual host configuration for the domain `samuelo.name.ng`, pointing it to:

```text
/var/www/lomolink
```

I enabled the site, checked the configuration and reloaded Apache.

I used the following command to validate the configuration:

```bash
sudo apache2ctl configtest
```

### Nginx

I also installed Nginx:

```bash
sudo apt install nginx -y
```

I created a server block for the domain and configured the document root:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name samuelo.name.ng www.samuelo.name.ng;

    root /var/www/lomolink;
    index index.html;
    error_page 404 /404.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

I enabled the configuration and tested it:

```bash
sudo nginx -t
```

Both web servers were tested separately to confirm that they could serve the website.

**Screenshots:**

- [Apache & Nginx configuration test](./screenshots/webserver_status.png)

## 9. Configuring Cloudflare DNS and Initial SSL

After deploying the website, I configured its DNS records in Cloudflare.

I created A records for:

| Name | Destination |
|---|---|
| @ | Azure VM public IP |
| www | Azure VM public IP |

I initially configured Cloudflare SSL/TLS using **Flexible** mode.

With Flexible SSL, the connection between a visitor's browser and Cloudflare is encrypted, but the connection between Cloudflare and the origin server uses HTTP.

This allowed the website to load over HTTPS, but the connection from Cloudflare to the VM was not encrypted.

**Screenshot:** [Cloudflare DNS configuration](./screenshots/DNS_config_on_cloudflare.png)

**Screenshot:** [Website loading over HTTPS](./screenshots/live_website_with_ssl.png)

## 10. Server Hardening and SSL/TLS Improvements

After completing the initial deployment, I made additional changes to reduce the server's exposure and improve the connection between Cloudflare and the Azure VM.

### 10.1 Removing Apache and Keeping Nginx

Although I had tested both Apache and Nginx, I decided to keep only Nginx on the server.

My reason was to focus on managing and securing one web server rather than maintaining two services that were not needed at the same time.

Before removing Apache, I confirmed that Nginx could serve the website independently.

I then saved a copy of the Apache virtual host configuration before removing Apache.

```bash
sudo apt purge apache2 apache2-utils -y
sudo apt autoremove -y
```

This removed Apache and its associated packages that were no longer needed.

Nginx became the only web server used for the project.

### 10.2 Restricting Direct Access to the Origin Server

Initially, my NSG allowed connections from any IP address on ports 80 and 443.

I changed this configuration to restrict inbound HTTPS traffic on port 443 to Cloudflare's published IP ranges.

I also removed the unrestricted inbound rules for ports 80 and 443.

The purpose of this change was to prevent visitors from bypassing Cloudflare and connecting directly to the Azure VM.

The website should receive public traffic through Cloudflare, while the NSG controls which source addresses can reach the origin server.

SSH access remained restricted to my own public IP address.

**Screenshot:** [Updated Azure NSG rules](./screenshots/updated-nsg-rules.png)

### 10.3 Generating a Cloudflare Origin Certificate

I generated an Origin Certificate from the Cloudflare dashboard.

I included the following hostnames:

- `samuelo.name.ng`
- `*.samuelo.name.ng`

Cloudflare provided a certificate and a private key.

**Screenshot:** [SSL Certificate Generation](./screenshots/generating_private_key_and_CSR.png)

**Screenshot:** [SSL Generated](./screenshots/private_key_and_CSR_generated.png)

I installed both files on the Ubuntu VM under:

```text
/etc/ssl/cloudflare/
```

The certificate and private key were saved separately.

I also restricted access to the private key:

```bash
sudo chmod 600 /etc/ssl/cloudflare/origin.key
```
**Screenshot:** [SSL and Permission](./screenshots/3.png)

This ensures that the private key has restricted file permissions.

**Important:** The origin certificate's private key is blurred out and not included in this repository. It also must never be shared publicly.

### 10.4 Configuring Nginx for HTTPS

I updated the Nginx server configuration to listen for HTTPS traffic on port 443.

The HTTPS server block uses the Cloudflare Origin Certificate and its corresponding private key.

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name samuelo.name.ng www.samuelo.name.ng;

    ssl_certificate     /etc/ssl/cloudflare/origin.pem;
    ssl_certificate_key /etc/ssl/cloudflare/origin.key;

    root /var/www/lomolink;
    index index.html;
    error_page 404 /404.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

I tested the Nginx configuration before reloading the service:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

I also tested the local HTTPS response from the VM:

```bash
curl -kI --resolve samuelo.name.ng:443:127.0.0.1 https://samuelo.name.ng
```

The `--resolve` option directed the test to the local VM, while keeping the domain name in the HTTPS request.

I used `-k` because Cloudflare Origin Certificates are intended to be trusted by Cloudflare, rather than by browsers as publicly trusted certificates.

### 10.5 Changing Cloudflare SSL/TLS to Full (strict)

After configuring the origin certificate and confirming that Nginx could serve HTTPS, I changed the Cloudflare SSL/TLS mode from **Flexible** to **Full (strict)**.

With Full (strict):

- The connection between the visitor and Cloudflare is encrypted.
- The connection between Cloudflare and the origin server is also encrypted.
- Cloudflare checks the origin certificate before connecting to the server.

This replaced the previous Flexible configuration, which used HTTP between Cloudflare and the VM.

**Screenshot:** [Cloudflare Full (strict) configuration](./screenshots/full-strict-mode.png)

**Screenshot:** [Nginx HTTPS configuration test](./screenshots/origin-certificate.png)

## 11. Testing the Cloudflare Proxy and Origin Firewall

After updating the NSG rules and SSL configuration, I tested the website to confirm that it was still accessible through Cloudflare.

The website loaded successfully while the Cloudflare proxy was enabled.

I then carried out another test using the `www` subdomain.

### Test 1: Disable the Cloudflare proxy

I temporarily disabled the proxy for the `www` DNS record.

This changed the record to DNS-only, meaning visitors would resolve the domain directly to the Azure VM instead of going through Cloudflare.

I attempted to access the website using:

```text
https://www.samuelo.name.ng
```

The connection failed.

This was the expected result because the origin server's inbound HTTPS rule only allowed Cloudflare IP ranges. The direct connection did not come from an allowed Cloudflare address.

**Screenshot:** [www proxy disabled](./screenshots/www-proxy-disabled.png)

**Screenshot:** [Access failure with proxy disabled](./screenshots/www-access-failed.png)

### Test 2: Restore the Cloudflare proxy

I enabled the Cloudflare proxy again for the `www` DNS record and tested the website.

The website loaded successfully.

This confirmed that the website could be accessed through Cloudflare while direct access from an unapproved source was blocked in my test.

**Screenshot:** [www proxy restored](./screenshots/www-proxy-restored.png)

## 12. Challenges and Troubleshooting

During the project, I encountered a few issues and worked through them.

### Website directory listing

The website initially displayed a directory listing instead of the actual page.

I discovered that the contents of the Astro `dist` folder were not placed directly inside the web server's document root.

I corrected the file placement so that `index.html` and the other generated files were inside `/var/www/lomolink`.

### CSS and static files not loading

After deployment, the website loaded but some CSS and static assets were missing.

I corrected the directory and file permissions, using `755` for directories and `644` for files.

After making the changes, the website loaded its static assets correctly.

### SSH and SCP connection issues

I encountered connection and authentication issues while transferring the website files.

I checked the SSH connection and used the correct private key with the SCP `-i` option to authenticate successfully.

### Cloudflare SSL configuration

I initially used Flexible SSL, which encrypted the connection between the browser and Cloudflare but not the connection from Cloudflare to the origin server.

I later installed an Origin Certificate on the VM and changed the SSL mode to Full (strict).

### Direct access to the origin server

After restricting inbound HTTPS traffic to Cloudflare IP ranges, I tested what happened when the `www` proxy was disabled.

The direct connection failed as expected. Restoring the proxy allowed the website to load again.

## 13. Lessons Learned

This project helped me understand how different parts of a web hosting environment work together.

Some of the things I learned include:

- Creating and managing Azure virtual machines.
- Configuring Virtual Networks and Network Security Groups.
- Connecting to Linux servers using SSH.
- Transferring website files using SCP.
- Building and deploying a static Astro website.
- Configuring Apache and Nginx to serve static websites.
- Managing DNS records through Cloudflare.
- Understanding the difference between Flexible and Full (strict) SSL modes.
- Installing and configuring an origin certificate.
- Restricting direct access to a server using source IP rules.
- Testing network restrictions instead of relying only on configuration.

## 14. Future Improvements

There are still areas I would like to improve:

- Complete the website contact form and connect it to a working form-handling service.
- Monitor the VM's CPU, memory and network usage.
- Review Nginx access and error logs regularly.
- Review and update the Cloudflare IP ranges used in the Azure NSG.
- Explore additional server-hardening measures.
- Configure automated backups for the website and important server configurations.

## 15. Project Outcome

I successfully deployed my Astro website to an Azure Ubuntu virtual machine and configured Nginx to serve it through Cloudflare.

I later removed Apache, installed a Cloudflare Origin Certificate, changed Cloudflare SSL/TLS to Full (strict), and restricted direct HTTPS access to the origin server using Azure Network Security Group rules.

I also tested the effect of disabling and restoring the Cloudflare proxy on the `www` subdomain.

The project gave me practical experience with cloud infrastructure, Linux administration, web server configuration, DNS, SSL/TLS and basic server security.
