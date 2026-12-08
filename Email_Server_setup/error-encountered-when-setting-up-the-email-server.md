# Postfix and Brevo SMTP Relay: Troubleshooting and Fixes

## Overview

During the email server setup, I encountered a few issues while configuring Postfix to send emails through Brevo.

Although the initial configuration was in place, some settings needed to be corrected before emails could be delivered successfully.

This document explains the errors I encountered, what caused them, how I investigated each problem, and the changes I made to fix them.

The troubleshooting process also helped me understand how Postfix handles SMTP authentication, sender addresses, email origins, and TLS encryption.

## Environment

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Operating System | Ubuntu |
| Mail Transfer Agent | Postfix 3.8.6 |
| SMTP Relay | Brevo |
| SMTP Port | 587 |
| Recipient | Gmail |
| Domain | `samuelo.name.ng` |

---

## Issue 1: Brevo Rejected the Azure VM Public IP

**Error message:**

```text
525 5.7.1 Unauthorized IP address
```

### What happened?

Postfix was able to connect to Brevo, but Brevo rejected the request because the public IP address of my Azure VM had not been authorized.

This meant the SMTP relay could not accept emails from my server.

### How I fixed it

I checked the public IP address assigned to my Azure VM and added it to the allowed IP configuration in Brevo.

After authorizing the IP, I sent another test email.

The Postfix log changed from the authorization error to:

```text
dsn=2.0.0, status=sent
(250 2.0.0 OK: queued as <...>)
```

This confirmed that Brevo had accepted the message and queued it for delivery.

---

## Issue 2: Incorrect Value in `/etc/mailname`

### What happened?

I noticed that the email origin was not using the correct domain.

After checking the Postfix configuration, I found:

```text
myorigin = /etc/mailname
```

Postfix was using the contents of `/etc/mailname` to determine the domain to append to locally generated email addresses.

However, the file contained:

```text
samuel@samuelo.name.ng
```

The problem was that `/etc/mailname` should contain the domain name only, not a complete email address.

### How I fixed it

I opened the file:

```bash
sudo nano /etc/mailname
```

Then corrected its contents to:

```text
samuelo.name.ng
```

I verified the change using:

```bash
postconf myorigin
cat /etc/mailname
```

Postfix now had the correct domain to use as its mail origin.

---

## Issue 3: Azure VM Hostname Appearing in the Sender Address

### What happened?

When I sent a test email from the Ubuntu VM, the sender address looked similar to:

```text
samuelo@samuelo-Webhost
```

Instead of using my actual domain, Postfix was using the local Linux username and the VM hostname.

The VM also had a longer internal hostname:

```text
samuelo-Webhost.kdfgqhc2tc0ujgup2ktekgafhc.madx.internal.cloudapp.net
```

I wanted outgoing emails to use:

```text
samuel@samuelo.name.ng
```

### How I fixed it

I used Postfix's `smtp_generic_maps` feature to rewrite outgoing sender addresses.

First, I created the mapping file:

```bash
sudo nano /etc/postfix/generic
```

I added the following entries:

```text
samuelo@samuelo-Webhost    samuel@samuelo.name.ng

samuelo@samuelo-Webhost.kdfgqhc2tc0ujgup2ktekgafhc.madx.internal.cloudapp.net    samuel@samuelo.name.ng
```

Next, I created the lookup database:

```bash
sudo postmap /etc/postfix/generic
```

Then enabled the mapping in Postfix:

```bash
sudo postconf -e 'smtp_generic_maps = hash:/etc/postfix/generic'
```

Finally, I restarted Postfix:

```bash
sudo systemctl restart postfix
```

I also tested whether the mapping was working:

```bash
postmap -q 'samuelo@samuelo-Webhost' hash:/etc/postfix/generic
```

Expected output:

```text
samuel@samuelo.name.ng
```

### Confirmation

After sending another test email, Gmail displayed:

```text
From: Ubuntu <samuel@samuelo.name.ng>
```

The email address was now correct, although the display name was still showing as Ubuntu.

I also checked the email authentication results in Gmail.

- SPF: PASS
- DKIM: PASS
- DMARC: PASS

This confirmed that the domain's email authentication records were working correctly.

![Screenshot: Email authentication results](./troubleshooting/1.png)

---

## Issue 4: SMTP Authentication Failure After Changing Credential Storage

### Background

During the initial configuration, I stored the SMTP credentials directly in the Postfix `main.cf` file using:

```text
smtp_sasl_password_maps = static:LOGIN:SMTP_KEY
```

I later decided to move the credentials into a separate file instead of keeping them directly in the main configuration.

I created:

```bash
sudo nano /etc/postfix/sasl_passwd
```

Then restricted access to the file:

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
```

I also generated the Postfix lookup database:

```bash
sudo postmap /etc/postfix/sasl_passwd
```

The relevant configuration became:

```text
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
```

### Error encountered

After making these changes, I started receiving the following error:

```text
dsn=5.7.0, status=bounced

(host smtp-relay.brevo.com[172.246.243.66] said:

502 5.7.0 Please authenticate first

(in reply to MAIL FROM command))
```

### What I checked

I checked the Postfix settings to confirm that authentication was enabled and that the correct credential file was being used.

I ran:

```bash
postconf smtp_sasl_password_maps
postconf smtp_sasl_auth_enable
postconf relayhost
```

The output showed:

```text
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd

smtp_sasl_auth_enable = yes

relayhost = smtp-relay.brevo.com:587
```

The problem was the entry in `sasl_passwd`.

The relay host and port in the credentials file did not match the relay configuration correctly. Because Postfix uses the relay destination as the lookup key, it could not find the credentials using the configured destination.

### How I fixed it

I corrected the entry in `/etc/postfix/sasl_passwd` so that the relay hostname and port matched the configured relay.

The correct format was:

```text
[smtp-relay.brevo.com]:587 YOUR_BREVO_SMTP_LOGIN:YOUR_BREVO_SMTP_KEY
```

I then rebuilt the lookup database:

```bash
sudo postmap /etc/postfix/sasl_passwd
```

And restarted Postfix:

```bash
sudo systemctl restart postfix
```

### Confirmation

After correcting the credentials mapping, I sent another test email.

The error was gone, and the Postfix log showed:

```text
dsn=2.0.0, status=sent
(250 2.0.0 OK: queued as <...>)
```

The email was successfully accepted by Brevo and delivered to Gmail.

![SMTP authentication troubleshooting](./troubleshooting/2.png)

![Successful email delivery](./troubleshooting/3.png)

---

## Issue 5: Sender Display Name Showing as Ubuntu

### What happened?

At this point, email delivery was working, and the sender address was correct.

However, Gmail displayed:

```text
Ubuntu <samuel@samuelo.name.ng>
```

I wanted the sender's display name to show my actual name instead of Ubuntu.

### How I investigated it

I checked the information associated with the local Linux user:

```bash
getent passwd samuelo
```

I found that the user's full-name field was set to Ubuntu.

![Sender display name](./troubleshooting/4.png)

### How I fixed it

I changed the user's full name using:

```bash
sudo chfn -f "Samuel Azure Server" samuelo
```

This updated the full-name information associated with the Linux account.

I sent another test email, and Gmail now displayed:

```text
Samuel Azure Server <samuel@samuelo.name.ng>
```

This change only affected the sender's display name. It did not change the SMTP credentials, connection, or email delivery configuration.

![Updated sender display name](./troubleshooting/5.png)

---

## Final Email Flow

After resolving the issues, the email delivery process looked like this:

```text
Azure VM (Ubuntu)
       |
       v
Postfix
       |
       | SMTP Authentication
       | TLS Encryption
       | TCP Port 587
       v
Brevo SMTP Relay
       |
       | Email Delivery
       v
Gmail (Recipient)
```

## Final Postfix Configuration

These were the important settings used at the end of the configuration:

```ini
relayhost = [smtp-relay.brevo.com]:587

smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous

smtp_tls_security_level = encrypt

smtp_generic_maps = hash:/etc/postfix/generic
```

The SMTP credentials were stored separately in `/etc/postfix/sasl_passwd`, with file permissions restricted to `600`.

The credential lookup database was generated using `postmap`.

## Summary of Issues and Fixes

| # | Issue | Root Cause | Fix |
|---|---|---|---|
| 1 | Unauthorized IP | Azure VM public IP was not authorized in Brevo | Added the IP to Brevo's allowed IP configuration |
| 2 | Incorrect mail origin | `/etc/mailname` contained an email address instead of a domain | Changed it to `samuelo.name.ng` |
| 3 | Incorrect sender address | Postfix was using the local hostname | Configured `smtp_generic_maps` |
| 4 | SMTP authentication failure | Credentials lookup key did not match the relay destination | Corrected `sasl_passwd` and rebuilt its database |
| 5 | Sender name showing Ubuntu | Linux user's full-name field was set to Ubuntu | Updated it using `chfn` |
| 6 | Credential exposure risk | SMTP credentials were initially stored directly in `main.cf` | Moved credentials to a separate file and restricted permissions |
| 7 | TLS configuration | Initial configuration did not enforce TLS | Set `smtp_tls_security_level = encrypt` |

## Final Validation

The following checks were completed successfully:

- [x] Postfix starts successfully.
- [x] Azure VM connects to Brevo on port 587.
- [x] Brevo accepts the Azure VM public IP.
- [x] SMTP authentication works.
- [x] SMTP credentials are stored separately from `main.cf`.
- [x] `sasl_passwd` has restricted file permissions.
- [x] TLS encryption is enforced for the relay connection.
- [x] Sender address uses `samuel@samuelo.name.ng`.
- [x] Sender display name shows as Samuel Azure Server.
- [x] Gmail receives the test email.
- [x] SPF authentication passes.
- [x] DKIM authentication passes.
- [x] DMARC authentication passes.

## What I Learned

The biggest lesson from this lab was that getting Postfix to send an email involves more than just installing the software and entering SMTP credentials.

I had to understand how the different parts work together.

First, the server needed to connect to Brevo. Then Brevo had to authorize the VM's public IP and accept the SMTP authentication details.

I also learned how Postfix handles sender addresses. The local Linux username and hostname can appear in outgoing emails if they are not configured properly. Using `smtp_generic_maps` allowed me to rewrite the sender address to use my domain.

Another important lesson was credential management. Storing SMTP credentials directly in `main.cf` was not a good approach, so I moved them into a separate file and restricted access using Linux file permissions.

Finally, I learned to use Postfix logs and configuration commands to investigate errors instead of randomly changing settings.

Each error helped me understand another part of how an email server works.
