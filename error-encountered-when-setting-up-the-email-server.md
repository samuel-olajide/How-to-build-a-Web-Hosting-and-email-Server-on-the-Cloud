# Postfix SMTP Relay Troubleshooting with Brevo — Full Log

## Overview

While setting up Postfix on an Azure Ubuntu VM to relay outgoing mail through Brevo, I ran into four separate issues before achieving a clean, secure, fully working configuration. Each is documented below with the actual error, root cause, and fix.

---

## Environment

- **Cloud:** Microsoft Azure
- **Operating System:** Ubuntu
- **Mail Transfer Agent:** Postfix 3.8.6
- **SMTP Relay:** Brevo
- **SMTP Port:** 587
- **Destination:** Gmail
- **Domain:** `samuelo.name.ng`

---

## Issue 1: Unauthorized IP Address

### Error

```text
525 5.7.1 Unauthorized IP address
```

### Cause

Brevo rejected the connection because the Azure VM's public IP address was not authorized on the Brevo account's allowed sender list.

### Fix

Checked the VM's current public IP and added it to the authorized IP configuration in Brevo. After this, the log changed from `525 5.7.1 Unauthorized IP address` to `dsn=2.0.0, status=sent`.

---

## Issue 2: Incorrect `/etc/mailname`

### Symptom

Outgoing mail was using an incorrect origin, traced back to Postfix's `myorigin` setting:

```text
myorigin = /etc/mailname
```

### Cause

`/etc/mailname` contained a full email address instead of just the domain:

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

---

## Issue 3: Internal Azure Hostname Leaking Into the Sender Address

### Symptom

The Azure VM's internal hostname was appearing in the envelope sender:

```text
samuelo@samuelo-Webhost
```

### Cause

Azure assigns an internal hostname like `samuelo-Webhost.kdfgqhc2tc0ujgup2ktekgafhc.madx.internal.cloudapp.net`, and the local system username (`samuelo`) combined with it to form the default sender — not a usable public email identity.

### Fix

Added a `smtp_generic_maps` rewrite so the internal sender was translated to the public domain address before mail left the server.

`/etc/postfix/generic`:

```text
samuelo@samuelo-Webhost    samuel@samuelo.name.ng
samuelo@samuelo-Webhost.kdfgqhc2tc0ujgup2ktekgafhc.madx.internal.cloudapp.net    samuel@samuelo.name.ng
```

```bash
sudo postmap /etc/postfix/generic
sudo postconf -e 'smtp_generic_maps = hash:/etc/postfix/generic'
sudo systemctl restart postfix
```

Verified the mapping directly:

```bash
postmap -q 'samuelo@samuelo-Webhost' hash:/etc/postfix/generic
```

Expected output: `samuel@samuelo.name.ng`

### Confirmation

Gmail's "Show original" view confirmed the rewrite worked:

```text
From: Ubuntu <samuel@samuelo.name.ng>
```

SPF, DKIM, and DMARC all passed under `samuelo.name.ng`, which would not have aligned correctly if the sender hadn't been properly rewritten to match the verified domain.

---

## Issue 4: Insecure Credential Storage, Then a SASL Authentication Failure

### Background

While iterating on the configuration, I briefly used a plaintext credential method:

```text
smtp_sasl_password_maps = static:LOGIN:SMTP_KEY
```

stored directly in `main.cf`. This is a security risk — `main.cf` is world-readable (644 permissions) by default, so any local user on the server could read the SMTP key in plaintext. I also had `smtp_tls_security_level = may` set at the same time, which permits falling back to an unencrypted connection rather than requiring TLS.

### Fix (credential storage)

Switched to a dedicated, permission-locked password file instead:

```bash
sudo nano /etc/postfix/sasl_passwd
# [smtp-relay.brevo.com]:587    LOGIN:SMTP_KEY
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd
```

```text
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
```

`sasl_passwd` is restricted to root (`600`), unlike `main.cf`, so the key is no longer readable by other local users. `encrypt` also ensures the connection to Brevo cannot silently downgrade to plaintext.

### Error after switching to the hash file

```text
dsn=5.7.0, status=bounced (host smtp-relay.brevo.com[172.246.243.66] said: 502 5.7.0 Please authenticate first (in reply to MAIL FROM command))
```

### Diagnosis

`postconf` confirmed all the relevant settings were correctly applied:

```bash
postconf smtp_sasl_password_maps   # hash:/etc/postfix/sasl_passwd
postconf smtp_sasl_auth_enable     # yes
postconf relayhost                 # smtp-relay.brevo.com:587
```

Despite correct configuration, Postfix was sending `MAIL FROM` without ever authenticating — meaning it wasn't finding a matching entry in `sasl_passwd` for the relay host it was connecting to. The host/port entry in `sasl_passwd` has to match `relayhost` exactly for Postfix to locate the right credentials for that connection; a mismatch between the two values causes Postfix to silently skip authentication rather than error out immediately.

### Fix

Corrected the entry in `sasl_passwd` so it matched `relayhost` exactly, then re-hashed and restarted:

```bash
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
```

### Result

```text
dsn=2.0.0, status=sent (250 2.0.0 OK: queued as <...>)
```

Mail delivered successfully to Gmail with SPF, DKIM, and DMARC all passing.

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

## Summary of Root Causes

| # | Issue | Root Cause | Fix |
|---|-------|------------|-----|
| 1 | Unauthorized IP | Azure VM's public IP not authorized in Brevo | Added IP to Brevo's authorized senders |
| 2 | Wrong mail origin | `/etc/mailname` held a full email address instead of a domain | Corrected to domain only |
| 3 | Internal hostname in sender | Azure's auto-generated hostname leaked into the envelope sender | `smtp_generic_maps` rewrite to public domain address |
| 4 | Insecure credentials, then auth failure | Plaintext credentials in `main.cf`; then a mismatch between `sasl_passwd` and `relayhost` | Moved to a permission-locked hash file with matching relay host/port, and enforced TLS `encrypt` |

---

## Final Validation

- [x] Postfix service starts successfully
- [x] Azure VM connects to Brevo SMTP on port 587
- [x] Brevo authenticates the connection via SASL
- [x] Azure public IP is authorized by Brevo
- [x] Credentials stored in a permission-restricted file, not `main.cf`
- [x] TLS enforced (`encrypt`, not `may`)
- [x] Sender address correctly rewritten from internal hostname to public domain
- [x] Gmail receives the message
- [x] SPF, DKIM, and DMARC all pass

## Takeaway

This exercise reinforced two things worth remembering for any SMTP relay setup: credential storage security matters as much as functional correctness, and when two config values are meant to reference the same thing (like a relay host in `sasl_passwd` and `main.cf`), they have to match exactly — a mismatch here fails silently with a generic authentication error rather than pointing at the actual discrepancy.
