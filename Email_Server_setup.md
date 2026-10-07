# In this lab, we will be setting up and email server.

1. To get started, we need to allow outbound rule on port 25 from the NSG settings <br> <img width="1913" height="642" alt="image" src="https://github.com/user-attachments/assets/6d91cfa0-2b90-4522-b00c-6bf9d3b1d1d7" />
2. Confirm if the rule apply by running ```telnet smtp.gmail.com 25``` or ```nc .zv smtp.gmail.com 25```
      > Because we're using a student account, port 25 is blocked by default by Azure for security and abuse purpose <br> <img width="806" height="118" alt="image" src="https://github.com/user-attachments/assets/94aff2de-99eb-429e-a538-38dfba7c5bf9" />
      > As a work around, we will be using a third party service like (SendGrid, Mailgun, or Bravo)
3. First, we need to install Postfix and Dovecot using ```sudo apt install postfix dovecot-imapd dovecot-pop3d -y```
   > We need Postfix because it is responsible for sending and receive emails (the SMTP server)
   > Dovecot will allow us sign in to our email accounts on any email application like Outlook, Gmail, Thunderbird, etc.
4. During the installation of the *Postfix* and *Dovecot*, select "Internet Site" and use your domain name
   > <img width="1243" height="721" alt="image" src="https://github.com/user-attachments/assets/14ad76b5-e7d3-4249-a208-8efef2c7fcc9" />
   > <img width="1437" height="582" alt="image" src="https://github.com/user-attachments/assets/15d87d44-3753-4957-83f6-df2490d53bef" />
   > <img width="1439" height="691" alt="image" src="https://github.com/user-attachments/assets/838b49ba-c43e-4552-ad04-fc4f5df0ae69" />
5. Now that Dovecot and Postfix are installed, we need to setup a free relay service with SendGrid, Mailgun, or Brevo to get an SMTP relay credentials
6. In this lab, we will be using Brevo

# How to configure Brevo on our email server 

1. Install SASL auth module ```sudo apt install libsasl2-modules -y```
2. Create a password file ```sudo nano /etc/postfix/sasl_passwd``` and add the following ```[smtp-relay.brevo.com]:587 YOUR_BRAVO_SMTP_LOGIN:YOUR_BROVO_SMTP_KEY``` <br> <img width="1461" height="93" alt="image" src="https://github.com/user-attachments/assets/dcb4fbc5-3439-4d31-a936-3b71e503ff2f" />
3. Secure and hash it using: ```sudo chmod 600 /etc/postfix/sasl_passwd``` ```sudo postmap /etc/postfix/sasl_passwd```
   > This will create ```sasl_passwd.db```, which is what postfix will read <br> <img width="1412" height="156" alt="image" src="https://github.com/user-attachments/assets/e0863ab2-2d05-4b2a-b29d-613651f22187" />
5. Edit the main.cf file by running ```sudo nano /etc/postfix/main.cf``` and add the line below:
   - relayhost = [smtp-relay.brevo.com]:587
   - smtp_sasl_auth_enable = yes
   - smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
   - smtp_sasl_security_options = noanonymous
   - smtp_tls_security_level = encrypt
<img width="1919" height="617" alt="image" src="https://github.com/user-attachments/assets/01d21df5-b939-4a75-9164-92e041967bb4" />
6. Restart Postfix: ```sudo systemctl restart postfix```
7. Then run a test ``` echo "Test mail body" | mail -s "Relay test" your-real-email@gmail.com```
   > You might get the following error message ```Command 'mail' not found, but can be installed with: sudo apt install mailutils```, read through the error message as the solution is alreday provided
9. After running the test email and you did not receive the email in your email inbox or spam folder, run ```sudo tail -f /var/log/mail.log``` to see what went wrong

<img width="1462" height="436" alt="image" src="https://github.com/user-attachments/assets/6c65574c-1f4a-4f8b-b0ec-8122543ec253" />
<img width="1761" height="205" alt="image" src="https://github.com/user-attachments/assets/08e14d10-8b40-45ce-92c5-4cc7a97ad975" />
