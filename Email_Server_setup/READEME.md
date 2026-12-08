# Setting Up an Email Server on an Azure Ubuntu VM Using Postfix, Dovecot and Brevo

## 1. Project Overview

In this lab, I will be setting up an email server on an Ubuntu Virtual Machine hosted on Microsoft Azure.

The goal is to install Postfix and Dovecot, then configure Postfix to send emails through a third-party SMTP relay service called Brevo.

We will use Brevo because Azure blocks outbound SMTP traffic on port 25 by default for some subscription types, including student accounts.

Instead of sending emails directly through an external mail server, we will use Brevo to handle email delivery.

## 2. Checking Outbound SMTP Connectivity

Before installing the email server software, we need to check whether our virtual machine can communicate with external SMTP servers.

### Step 1: Allow outbound traffic on port 25

First, navigate to the Network Security Group (NSG) associated with your virtual machine.

Under **Outbound security rules**, create a rule that allows outbound traffic on TCP port 25.

This allows the VM's network security group to permit traffic through that port.

![Screenshot: Azure NSG outbound rule](./screenshots/readme/1.png)

### Step 2: Test the SMTP connection

After creating the rule, connect to your Ubuntu VM and run:

```bash
telnet smtp.gmail.com 25
```

Alternatively, you can use Netcat:

```bash
nc -vz smtp.gmail.com 25
```

These commands help us check whether the VM can establish a connection to Gmail's SMTP server on port 25.

However, I encountered a connection issue during the test.

![Screenshot: SMTP connection test](./screenshots/readme/2.png)

**Why did this happen?**

Because we are using an Azure student account, outbound SMTP traffic on port 25 is restricted by Azure.

Creating an outbound rule in the NSG does not remove this restriction because the restriction is enforced separately by Azure's platform.

**What is the workaround?**

Instead of sending emails directly through port 25, we can use a third-party SMTP relay service.

Some examples include:

- Brevo
- SendGrid
- Mailgun

These services allow us to send emails through an authenticated SMTP connection, usually over port 587.

For this lab, we will use Brevo.

## 3. Installing Postfix and Dovecot

Now that we understand the SMTP restriction, we can install the software needed to run our email services.

Run the following command:

```bash
sudo apt install postfix dovecot-imapd dovecot-pop3d -y
```

Here's what each package does:

- **Postfix:** Handles email delivery using SMTP. It is responsible for sending and receiving email messages.
- **Dovecot IMAP:** Allows email applications to access and manage messages stored on the mail server.
- **Dovecot POP3:** Provides another way for email applications to retrieve messages from the mail server.

In simple terms, Postfix handles email delivery, while Dovecot provides access to stored emails.

### Step 1: Configure Postfix during installation

During the Postfix installation, an installation screen will appear asking you to select the general type of mail configuration.

Select:

**Internet Site**

This option configures Postfix to operate as an internet-facing mail server.

![Screenshot: Postfix configuration](./screenshots/readme/3.png)

### Step 2: Enter your system mail name

The next screen will ask for your system mail name.

Enter your domain name.

For example:

```text
example.com
```

This identifies the domain associated with your mail server.

![Screenshot: System mail name](./screenshots/readme/4.png)

Continue with the remaining installation prompts.

![Screenshot: Postfix installation](./screenshots/readme/5.png)

Once the installation is complete, Postfix and Dovecot will be installed on the server.

## 4. Setting Up Brevo as an SMTP Relay

We have installed Postfix, but we still need a way to send emails because Azure restricts outbound SMTP traffic on port 25.

This is where Brevo comes in.

Brevo provides an SMTP relay service that allows our server to send emails through its SMTP infrastructure.

First, create a Brevo account and obtain your SMTP credentials from the SMTP settings section.

You will need:

- SMTP server: `smtp-relay.brevo.com`
- SMTP port: `587`
- SMTP login
- SMTP key

Keep your SMTP credentials private. Do not upload them to GitHub or include them in screenshots.

## 5. Configuring Brevo on Postfix

Now that we have our SMTP credentials, we can configure Postfix to use Brevo whenever it needs to send an email.

### Step 1: Install the SASL authentication module

Run:

```bash
sudo apt install libsasl2-modules -y
```

**Why do we need this?**

Brevo requires authentication before allowing our server to send emails.

The SASL authentication module provides Postfix with the components needed to authenticate with the SMTP relay.

### Step 2: Create the SMTP credentials file

Next, create a file where Postfix will read the Brevo login details.

Run:

```bash
sudo nano /etc/postfix/sasl_passwd
```

Add the following line:

```text
[smtp-relay.brevo.com]:587 YOUR_BREVO_SMTP_LOGIN:YOUR_BREVO_SMTP_KEY
```

Replace the placeholders with your actual Brevo SMTP login and SMTP key.

![Screenshot: Brevo SMTP credentials](./screenshots/readme/6.png)

Save the file and exit the editor.

### Step 3: Secure and hash the credentials

Since the file contains login credentials, we need to restrict access to it.

First, run:

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
```

This ensures that only the file owner can read and write to the file.

Next, run:

```bash
sudo postmap /etc/postfix/sasl_passwd
```

This creates a hashed database file called:

```text
/etc/postfix/sasl_passwd.db
```

Postfix will use this database to retrieve the SMTP login details when connecting to Brevo.

![Screenshot: SASL password database](./screenshots/readme/7.png)

### Step 4: Configure the Postfix main configuration file

Next, we need to tell Postfix to use Brevo as its SMTP relay.

Open the main Postfix configuration file:

```bash
sudo nano /etc/postfix/main.cf
```

Add the following settings:

```ini
relayhost = [smtp-relay.brevo.com]:587

smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_security_level = encrypt
```

Here's what each setting does:

- `relayhost`: Tells Postfix to forward outgoing emails through Brevo instead of delivering them directly.
- `smtp_sasl_auth_enable`: Enables authentication when connecting to the SMTP relay.
- `smtp_sasl_password_maps`: Tells Postfix where to find the SMTP login credentials.
- `smtp_sasl_security_options`: Prevents anonymous authentication.
- `smtp_tls_security_level`: Requires an encrypted TLS connection when communicating with the SMTP relay.

![Screenshot: Postfix main configuration](./screenshots/readme/8.png)

Save the changes and exit the editor.

### Step 5: Restart Postfix

After updating the configuration, restart Postfix so the changes can take effect.

Run:

```bash
sudo systemctl restart postfix
```

You can also check whether the service is running:

```bash
sudo systemctl status postfix
```

## 6. Testing Email Delivery

Now that Postfix is configured to use Brevo, we need to test whether our server can successfully send an email.

### Step 1: Install Mailutils

Before sending the test email, we need a command-line mail utility.

Run:

```bash
sudo apt install mailutils -y
```

Mailutils provides the `mail` command, which allows us to send emails directly from the terminal.

If you try to send an email before installing it, you may encounter an error similar to:

```text
Command 'mail' not found, but can be installed with:
sudo apt install mailutils
```

The error message already provides the solution, so we can install the missing package.

### Step 2: Send a test email

Run the following command:

```bash
echo "Test mail body" | mail -s "Relay test" your-real-email@gmail.com
```

Replace `your-real-email@gmail.com` with an email address you can access.

Here's what the command does:

- `echo`: Creates the message we want to send.
- `|`: Passes the message to the next command.
- `mail`: Sends the email.
- `-s`: Specifies the email subject.

If everything is configured correctly, Brevo should receive the request and attempt to deliver the email to the recipient.

Check both your inbox and spam folder.

### Step 3: Check the mail logs if delivery fails

If you don't receive the test email, don't immediately assume that the configuration is wrong.

We need to check the mail logs to understand what happened.

Run:

```bash
sudo tail -f /var/log/mail.log
```

This displays the latest mail server logs and continues updating as new events occur.

The logs can help us identify issues such as:

- Authentication failures.
- SMTP connection problems.
- Incorrect relay configuration.
- TLS errors.
- Email delivery rejections.

You can stop watching the logs by pressing `Ctrl + C`.

![Screenshot: Mail server logs](./screenshots/readme/9.png)

![Screenshot: Email delivery test](./screenshots/readme/10.png)

## 7. What I Achieved

In this lab, I:

1. Created an outbound security rule in Azure to allow SMTP traffic.
2. Tested outbound SMTP connectivity and identified Azure's port 25 restriction.
3. Installed Postfix and Dovecot on an Ubuntu virtual machine.
4. Created a Brevo account and obtained SMTP relay credentials.
5. Configured Postfix to authenticate with Brevo.
6. Installed Mailutils to send test emails from the terminal.
7. Used mail logs to troubleshoot email delivery issues.

## 8. Important Notes

This lab focuses on configuring outgoing email delivery through Brevo.

Although I installed Dovecot, a complete incoming email setup would require additional configuration, including mailbox storage, IMAP/POP3 settings, DNS records such as MX, and appropriate TLS certificates.

Also, for reliable email delivery, the sending domain should be authenticated in Brevo using the DNS records it provides, such as SPF and DKIM.

The SMTP credentials should always be protected and excluded from public repositories.
