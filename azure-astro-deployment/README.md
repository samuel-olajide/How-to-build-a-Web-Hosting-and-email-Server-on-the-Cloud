# Hosting an Astro Website on Azure Ubuntu VM with Apache, Nginx and Cloudflare

## 1. Project Overview

In this project, I deployed a static website built with Astro to a Virtual Machine (VM) on Microsoft Azure.

I used Ubuntu 24.04 LTS as the operating system and tested two web servers, Apache and Nginx, to serve the website. I also connected my custom domain, `samuelo.name.ng`, through Cloudflare.

The goal was to understand how to host a website on my own cloud server instead of relying on traditional shared hosting.

I worked through the setup myself, from creating the Azure infrastructure to deploying the website and fixing the issues I encountered along the way.

### What I wanted to achieve

- Create a Linux virtual machine on Azure.
- Set up a private network using Azure Virtual Network.
- Secure remote access using SSH keys.
- Install and configure Apache and Nginx.
- Deploy my Astro website to the server.
- Point my domain to the Azure VM using Cloudflare.
- Configure SSL/TLS.
- Understand how to troubleshoot common server and deployment issues.

## 2. Tools and Technologies

| Technology | How I used it |
|---|---|
| Microsoft Azure | Provided the cloud server and network infrastructure. |
| Ubuntu 24.04 LTS | Operating system running on the VM. |
| Azure Virtual Network | Provided the private network for the VM. |
| Network Security Group | Controlled which network connections could reach the VM. |
| Apache | One of the web servers I tested. |
| Nginx | Another web server I tested. |
| Astro | Framework used to build the website. |
| Cloudflare | Managed the domain DNS and SSL/TLS. |
| SSH | Allowed me to connect to the server remotely. |
| SCP | Used to transfer website files securely. |
| GitHub | Used to document the project. |

## 3. Creating the Azure Infrastructure

### Creating the Virtual Network

I created an Azure Virtual Network (VNet) to provide a private network for the virtual machine.

A VNet allows Azure resources to communicate with each other within a defined network. It also provides the foundation for configuring network access and security.

I also used Azure resource tags to identify and organise my resources.

### Creating the Virtual Machine

After creating the VNet, I created a Linux virtual machine and connected it to the existing network.

These were the specifications I selected:

| Configuration | Value |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| VM Size | Standard B2ts v2 |
| vCPUs | 2 |
| Memory | 1 GiB |
| Authentication | SSH public key |
| Public IP | Assigned |
| Virtual Network | Existing Azure VNet |

I selected SSH public key authentication instead of password authentication. This allows me to connect to the server using a private key rather than entering a server password.

### Configuring Network Security

I configured a Network Security Group (NSG) to control incoming connections to the VM.

An NSG works like a network traffic filter. It allows or denies connections based on rules such as source IP, destination port and protocol.

The inbound rules I configured were:

| Port | Protocol | Purpose | Access |
|---|---|---|---|
| 22 | TCP | SSH remote access | My public IP only |
| 80 | TCP | HTTP website access | Internet |
| 443 | TCP | HTTPS website access | Internet |

I restricted SSH access to my public IP to reduce exposure to unauthorised connection attempts.

HTTP and HTTPS were allowed from the internet so visitors could access the website.

During VM creation, I selected **None** under Public inbound ports. I added the required inbound rules manually through the NSG afterwards.

## 4. Connecting to the Ubuntu Server

I used Windows PowerShell to connect to the VM remotely.

```bash
ssh -i "PATH_TO_PRIVATE_KEY" username@SERVER_PUBLIC_IP
```

The command uses SSH to establish a secure connection to the Ubuntu server.

- `-i` specifies the private key to use.
- `username` is the Linux account on the VM.
- `SERVER_PUBLIC_IP` is the public IP assigned to the VM.

I used the private key generated or selected during the VM setup to authenticate.

## 5. Preparing the Server

Before installing the web server, I updated the Ubuntu packages.

```bash
sudo apt update
sudo apt upgrade -y
```

`apt update` refreshes the list of available packages, while `apt upgrade` installs available updates.

### Creating the Website Directory

I created a directory where the website files would be stored.

```bash
sudo mkdir -p /var/www/lomolink
```

I then gave my Linux user ownership of the directory.

```bash
sudo chown $USER:$USER /var/www/lomolink
```

This allowed me to upload website files without needing root access for every transfer.

Both Apache and Nginx were configured to use `/var/www/lomolink` as the website's document root.

## 6. Building and Deploying the Astro Website

I built the Astro website on my local computer before transferring it to the Azure server.

```bash
npm run build
```

Astro generated the production version of the website inside the `dist` directory.

This directory contains the HTML, CSS, JavaScript and other static files required to display the website.

### Transferring Files Using SCP

I used SCP (Secure Copy Protocol) to transfer the contents of the `dist` directory to my Azure VM.

```bash
scp -i "PATH_TO_PRIVATE_KEY" -r ./dist/. username@SERVER_PUBLIC_IP:/var/www/lomolink/
```

I used SCP instead of FTP because SCP transfers files through SSH. This meant I could reuse my existing SSH access without opening additional FTP ports.

### Setting File Permissions

After uploading the files, I configured the directory and file permissions.

For directories:

```bash
sudo find /var/www/lomolink -type d -exec chmod 755 {} \;
```

For files:

```bash
sudo find /var/www/lomolink -type f -exec chmod 644 {} \;
```

The directory permissions allow Apache or Nginx to access the website folders, while the file permissions allow them to read the website files.

This also resolved a CSS loading issue I encountered after the initial deployment.

## 7. Option A: Installing and Configuring Apache

I first tested Apache as the web server.

Apache receives HTTP requests from visitors and serves the requested website files.

### Installing Apache

```bash
sudo apt install apache2 -y
```

I checked that the service was running:

```bash
sudo systemctl status apache2
```

### Configuring an Apache Virtual Host

A virtual host tells Apache which website to serve when a request comes in for a particular domain name.

I created a configuration file:

```bash
sudo nano /etc/apache2/sites-available/lomolink.conf
```

I added the following configuration:

```apache
<VirtualHost *:80>
    ServerName samuelo.name.ng
    ServerAlias www.samuelo.name.ng
    DocumentRoot /var/www/lomolink

    <Directory /var/www/lomolink>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/lomolink_error.log
    CustomLog ${APACHE_LOG_DIR}/lomolink_access.log combined
</VirtualHost>
```

Some important parts of this configuration:

- `ServerName` identifies the main domain.
- `ServerAlias` allows the www version of the domain.
- `DocumentRoot` tells Apache where the website files are stored.
- `Options -Indexes` prevents visitors from seeing a directory listing when there is no index file.
- `AllowOverride All` allows `.htaccess` files to override permitted settings.
- `Require all granted` allows visitors to access the website files.

### Enabling the Virtual Host

I enabled the configuration:

```bash
sudo a2ensite lomolink.conf
```

Then I checked for configuration errors:

```bash
sudo apache2ctl configtest
```

After receiving a successful configuration test, I reloaded Apache:

```bash
sudo systemctl reload apache2
```

## 8. Option B: Installing and Configuring Nginx

After testing Apache, I also installed Nginx to understand how another popular web server works.

Nginx can serve static website files and can also be used as a reverse proxy.

### Installing Nginx

```bash
sudo apt install nginx -y
```

### Creating an Nginx Server Block

In Nginx, a server block performs a similar function to an Apache virtual host. It tells Nginx how to handle requests for a particular domain.

I created a configuration file:

```bash
sudo nano /etc/nginx/sites-available/lomolink
```

I added:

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

The important settings include:

- `listen 80` tells Nginx to accept HTTP requests on port 80.
- `server_name` specifies the domain names.
- `root` points to the website directory.
- `index` identifies the default homepage.
- `try_files` checks whether the requested file or directory exists before returning a 404 error.

### Enabling the Configuration

I created a symbolic link to enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/lomolink /etc/nginx/sites-enabled/
```

I tested the configuration:

```bash
sudo nginx -t
```

If the test passes, I can reload Nginx:

```bash
sudo systemctl reload nginx
```

If Nginx has not been started yet, I start it with:

```bash
sudo systemctl start nginx
```

## 9. Testing Apache and Nginx

One thing I learned during this project is that Apache and Nginx cannot both listen on the same IP address and port at the same time.

Both were configured to use port 80 for HTTP. Therefore, I tested them separately.

### Testing Apache

I stopped both services and started Apache:

```bash
sudo systemctl stop nginx apache2
sudo systemctl start apache2
```

### Testing Nginx

I stopped both services and started Nginx:

```bash
sudo systemctl stop nginx apache2
sudo systemctl start nginx
```

To check which service was listening on port 80, I used:

```bash
sudo ss -tlnp | grep ':80'
```

### Choosing Which Server Starts Automatically

After testing both servers, I can choose which one should run automatically when the VM restarts.

For example, to use Nginx:

```bash
sudo systemctl disable --now apache2
sudo systemctl enable --now nginx
```

This prevents the two services from competing for port 80 after a reboot.

## 10. Connecting the Domain Through Cloudflare

After confirming that the website was working on the Azure VM, I connected my custom domain through Cloudflare.

I created the following DNS records:

| Type | Name | Content |
|---|---|---|
| A | @ | Azure VM public IP |
| A | www | Azure VM public IP |

The A record connects a domain name to an IPv4 address.

I used the Azure VM's public IP as the destination so visitors could reach the website using my domain instead of entering the IP address directly.

## 11. Configuring SSL/TLS on Cloudflare

I configured Cloudflare SSL/TLS using **Flexible mode**.

This allows visitors to access the website through HTTPS.

The connection works as follows:

- Visitor to Cloudflare: HTTPS.
- Cloudflare to Azure VM: HTTP.

This means the connection between the visitor and Cloudflare is encrypted, but the connection between Cloudflare and the Azure server is not.

For a future improvement, I plan to configure an origin certificate and move to Full (Strict) mode so the connection between Cloudflare and the server is also encrypted.

## 12. Challenges I Encountered and How I Fixed Them

During the deployment, I encountered a few issues. Here are the problems and what I did to resolve them.

### Issue 1: SSH Connection Timeout During SCP

**What happened?**

When I first tried to transfer the website files, SCP returned a connection timeout error on port 22.

```text
connect to address SERVER_IP port 22: Connection timed out
```

**What I checked:**

I reviewed the Azure Network Security Group and checked whether port 22 was accessible.

**How I resolved it:**

I tested the connection from Windows PowerShell and used the correct SSH private key when running SCP.

### Issue 2: SSH Public Key Authentication Error

**What happened?**

I received a public key authentication error when trying to connect through PowerShell.

**How I resolved it:**

I specified the correct private key using the `-i` option.

```bash
ssh -i "PATH_TO_PRIVATE_KEY" username@SERVER_PUBLIC_IP
```

This allowed me to authenticate successfully.

### Issue 3: Apache Displaying a Directory Listing

**What happened?**

Instead of displaying my website, Apache showed an index of the website directory.

**What I discovered:**

The generated website files were not directly inside the configured document root.

**How I resolved it:**

I moved the contents of the Astro `dist` directory into `/var/www/lomolink`, where Apache expected to find `index.html`.

### Issue 4: Website Loading Without CSS

**What happened?**

The homepage loaded, but the CSS was missing, making the website appear without its normal styling.

**How I resolved it:**

I corrected the permissions on the website directories and files.

- Directories: 755
- Files: 644

After making this change, the browser could load the CSS and other static assets correctly.

### Issue 5: Domain Not Loading Correctly

**What happened?**

After connecting the domain to the Azure public IP, the website did not initially load correctly.

**How I resolved it:**

I reviewed the Cloudflare SSL/TLS settings and selected Flexible mode.

The website subsequently loaded through the custom domain.

## 13. What I Learned

This project helped me understand several areas of cloud and Linux administration through practical work.

Some of the things I learned include:

- Creating and configuring Azure virtual machines.
- Understanding how Virtual Networks and Network Security Groups work.
- Connecting to Linux servers using SSH keys.
- Transferring website files securely using SCP.
- Installing and configuring Apache and Nginx.
- Understanding Apache virtual hosts and Nginx server blocks.
- Managing Linux file ownership and permissions.
- Connecting custom domains through Cloudflare.
- Understanding how Cloudflare SSL/TLS modes work.
- Troubleshooting website deployment and connectivity problems.

## 14. Future Improvements

There are still a few things I want to improve on this project:

- Complete and test the website contact form.
- Configure Cloudflare Full (Strict) with an origin certificate.
- Automate website deployment using GitHub Actions.
- Set up regular server backups.
- Add server monitoring and logging.
- Review the VM's resource usage and sizing.
- Apply additional Linux server security measures.

## 15. Project Outcome

I successfully deployed my Astro website to an Azure Ubuntu 24.04 virtual machine.

The website is accessible through my custom domain, `samuelo.name.ng`, with HTTPS enabled through Cloudflare.

I also installed and tested Apache and Nginx separately, using the same website directory.

This project gave me practical experience with cloud infrastructure, Linux administration, web server configuration, DNS management, and website deployment.
