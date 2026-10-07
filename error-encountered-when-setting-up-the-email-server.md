# Postfix SMTP Relay Troubleshooting with Brevo

## Overview

I set up Postfix on an Azure Ubuntu VM to send outgoing emails through Brevo SMTP and deliver them to Gmail.

The setup worked eventually, but I ran into a few problems along the way. I documented the errors I encountered, what I checked, and how I fixed each one.

---

## Environment

- **Cloud:** Microsoft Azure
- **Operating System:** Ubuntu
- **Mail Transfer Agent:** Postfix 3.8.6
- **SMTP Relay:** Brevo
- **SMTP Port:** 587
- **Recipient:** Gmail
- **Domain:** `samuelo.name.ng`

---

## Issue 1: Brevo Rejected the Azure VM IP

### Error

```text
525 5.7.1 Unauthorized IP address
```

### Cause

Postfix was able to connect to Brevo, but Brevo rejected the connection because the public IP of my Azure VM had not been authorized.

### Fix

I checked the current public IP of the VM and added it to the allowed IP configuration in Brevo. After that, the Postfix log from: `525 5.7.1 Unauthorized IP address` to `dsn=2.0.0, status=sent (250 2.0.0 OK: queued as <...>)`.

This confirmed that Brevo was now accepting the messages from Postfix.

---

## Issue 2: Wrong Value in `/etc/mailname`

### Symptom

Outgoing mail was using an incorrect origin, traced back to Postfix's `myorigin` setting:

```text
myorigin = /etc/mailname
```

### What happened

I noticed that /etc/mailname contained:

```text
samuel@samuelo.name.ng
```

Postfix expects this file to contain only the domain.

### Fix

Corrected the file to contain only:

```text
samuelo.name.ng
```

Verified with:

```bash
postconf myorigin
cat /etc/mailname
```
Postfix now uses samuelo.name.ng as the mail origin.

---

## Issue 3: Azure Hostname Appearing in the Sender

### What happened

When I sent a test email from the Ubuntu VM, Postfix was using a sender similar to:

```text
samuelo@samuelo-Webhost
```
This was coming from the local Linux username and the VM hostname.

The Azure VM also has a longer internal hostname:

```text
samuelo-Webhost.kdfgqhc2tc0ujgup2ktekgafhc.madx.internal.cloudapp.net
```

But I wanted outgoing mail to use my actual domain: ```samuel@samuelo.name.ng```

### Fix

I created `/etc/postfix/generic` and added:

```text
samuelo@samuelo-Webhost    samuel@samuelo.name.ng
samuelo@samuelo-Webhost.kdfgqhc2tc0ujgup2ktekgafhc.madx.internal.cloudapp.net    samuel@samuelo.name.ng
```

Then I created the lookup database and enabled the mapping:

```bash
sudo postmap /etc/postfix/generic
sudo postconf -e 'smtp_generic_maps = hash:/etc/postfix/generic'
sudo systemctl restart postfix
```

I also checked that the mapping worked:

```bash
postmap -q 'samuelo@samuelo-Webhost' hash:/etc/postfix/generic
```

Expected output: `samuel@samuelo.name.ng`

### Confirmation

After sending another test, Gmail showed:

```text
From: Ubuntu <samuel@samuelo.name.ng>
```

The display name was still "Ubuntu", but the email address itself was now correct.

Gmail also showed:
   - SPF: PASS
   - DKIM: PASS
   - DMARC: PASS
So the domain authentication was working correctly.
<img width="1540" height="503" alt="image" src="https://github.com/user-attachments/assets/6c223924-d293-43b8-b27a-5a753cfb3e1d" />

---


## Issue 4: SMTP Credentials and Authentication Error

### Background

During the setup, I initially put the SMTP credentials directly in main.cf using:

```text
smtp_sasl_password_maps = static:LOGIN:SMTP_KEY
```
I later changed this because I didn't want the SMTP credential sitting directly in the main Postfix configuration file.

I  moved the credentials to: `/etc/postfix/sasl_passwd` and restricted the file: `sudo chmod 600 /etc/postfix/sasl_passwd`

I then created the Postfix lookup database: `sudo postmap /etc/postfix/sasl_passwd` The relevant configuration became: 
```bash
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
```
Using encrypt also means Postfix requires an encrypted connection when connecting to the relay.

After making the change, I got:
```
dsn=5.7.0, status=bounced
(host smtp-relay.brevo.com[172.246.243.66] said:
502 5.7.0 Please authenticate first
(in reply to MAIL FROM command))
```
I rechecked the Postfix settings by running the following:

```bash
postconf smtp_sasl_password_maps
postconf smtp_sasl_auth_enable
postconf relayhost
```
The output shows:

```text
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_auth_enable = yes
relayhost = smtp-relay.brevo.com:587
```

The problem turned out to be the entry in sasl_passwd. The relay host and port needed to match the relay configuration correctly so Postfix could find the credentials.


### Fix

I corrected the entry in sasl_passwd, rebuilt the database, and restarted Postfix:

```bash
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
```

After that, the error was gone and the log showed:

```text
dsn=2.0.0, status=sent (250 2.0.0 OK: queued as <...>)
```
The email was delivered to Gmail successfully.

<img width="1470" height="250" alt="image" src="https://github.com/user-attachments/assets/b02aca0a-0a19-4b6d-8f13-17bdacab5917" />
<img width="1255" height="772" alt="image" src="https://github.com/user-attachments/assets/e00b2375-14c2-4346-b016-245c7b11ea9b" />

---

## Issue 5: Display Name Showing as "Ubuntu" Instead of a Real Name
 
At this point, everything was working, but Gmail was showing:

```text
Ubuntu <samuel@samuelo.name.ng>
```
<img width="1474" height="273" alt="image" src="https://github.com/user-attachments/assets/80880992-fee4-4eef-b82b-b84b5e62ae68" />
The email address was correct. I just wanted the sender name to show my actual name.
 
I checked the local user's information: `getent passwd samuelo` and the full-name field was set to Ubuntu.

I changed the user's full name with: ```sudo chfn -f "Samuel Azure Server" samuelo```, the sent another test email and Gmail now showed: 
```test
Samuel Azure Server <samuel@samuelo.name.ng>
```

This only changed the display name. It didn't affect the SMTP connection, authentication, or email delivery.

<img width="838" height="228" alt="image" src="https://github.com/user-attachments/assets/8f3dafdb-cb45-46fb-b864-2f4a9d3a2bcc" />

---

## Final Email Flow

```text
Azure VM (Ubuntu)
   │
   ▼
Postfix (SMTP client, SASL-authenticated, TLS-encrypted)
   │  TCP 587
   ▼
Brevo (SMTP Relay)
   │  Authenticated delivery
   ▼
Gmail (Recipient)
```

---


## Final Configuration

At the end of the troubleshooting, the important pieces were:

```test
relayhost = smtp-relay.brevo.com:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
smtp_generic_maps = hash:/etc/postfix/generic
```

The SMTP password file was also protected with: ```600 permissions```, so other local users couldn't simply read the credentials.


## Summary of Root Causes

| # | Issue | What was wrong | What I changed |
|---|-------|------------|-----|
| 1 | Brevo rejected the VM | Azure public IP wasn't authorized | Added IP to Brevo's authorized senders |
| 2 | Wrong mail origin | `/etc/mailname` held a full email address instead of a domain | Corrected to domain only |
| 3 | Wrong sender address | Azure hostname was being used | `smtp_generic_maps` rewrite to public domain address |
| 4 | Insecure credentials, then auth failure | Plaintext credentials in `main.cf`; then a mismatch between `sasl_passwd` and `relayhost` | Moved to a permission-locked hash file with matching relay host/port, and enforced TLS `encrypt` |
| 5 | SMTP authentication error | Postfix couldn't use the correct relay credentials | Corrected sasl_passwd and rebuilt the hash |
| 6 | Unencrypted SMTP possibility | TLS was set to **may** | Changed it to **encrypt** |
| 7 | Sender name showed Ubuntu | Ubuntu user's full name was set to Ubuntu | Changed it with `chfn` |

---

## Final Validation

- [x] Postfix starts successfully
- [x] Azure VM connects to Brevo on port 587
- [x] Brevo accepts the SMTP connection
- [x] Azure public IP is authorized in Brevo
- [x] SMTP credentials are stored separately from `main.cf`
- [x] sasl_passwd is protected with `600 permissions`
- [x] TLS is enforced
- [x] Sender address is rewritten to `samuel@samuelo.name.ng`
- [x] Sender name shows as `Samuel Azure Server`
- [x] Gmail receives the email
- [x] SPF passes
- [x] DKIM passes
- [x] DMARC passes

## What I Learned

The main thing I learned from this setup is that getting Postfix to send an email is only part of the job. I had to check each stage separately.

First, Postfix had to be able to connect to Brevo. Then Brevo had to accept the VM's IP and authenticate the SMTP connection. After that, I had to make sure the sender address was using my actual domain instead of the Azure hostname.

I also learned not to put SMTP credentials directly in main.cf. Moving them to a separate file and restricting the file permissions is a much better approach.

Finally, when something goes wrong, the Postfix logs are useful for figuring out exactly where the problem is instead of changing random settings and hoping something works.
