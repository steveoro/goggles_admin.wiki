# HOWTO: SysOps: Full web-app server setup, step-by-step

## Step 3: Mailer config.

A local mail server is required either to directly dispatch the system mails or to forward them to an external Mailer service.


### Add a mail server (either Sendmail or Postfix):

Make sure first that the hostname used during configuration matches the domain to allow for a quick configuration:

- [HOW-TO Install Postfix as send-only SMTP server](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-as-a-send-only-smtp-server-on-ubuntu-14-04)
- [Ubuntu help on Postfix](https://help.ubuntu.com/community/Postfix#Configuration)
- [Ubuntu LTS Server guide help on Postfix](https://help.ubuntu.com/lts/serverguide/postfix.html)

_[Remote]_

    $ apt-get install mailutils


Select "Internet site" and accept the proposed domain.

We can now have 2 cases. Either the remote bare server allows outgoing traffic to port 25 or it doesn't.
Try, for example:

    $ telnet alt1.gmail-smtp-in.l.google.com 25


If the connection times-out, it's possible that the current server doesn't allow outgoing connections to port 25 for security (or commercial) reasons.


#### Case 1: port 25 _blocked_

1. _(Case #1)_ If the outgoing traffic to port 25 is **blocked**, create a free relay-mail account on (for example) _Sparkpost.com_, which allows 100K free outgoing emails via SMTP (as of April 2016). After confirming the account, you'll have an API key to be used in the below Postfix config file.

- [Configure Postfix to Send Mail Using an External SMTP Server](https://www.linode.com/docs/email/postfix/postfix-smtp-debian7)
- [Sending email is one of the hardest job in computer science](http://blog.codinghorror.com/so-youd-like-to-send-some-email-through-code/)

1.0 (For example,) Register a _new account_ or _log into_ [Sparkpost dashboard](https://app.sparkpost.com/account/smtp)

1.1 The account must be associated to **verified** sending domains by editing the DNS records with custom SPF Text records & DKIM records for SPAM prevention & acceptance, like these ones:

------8<-------[SPF Text additional record]
*(USE THE VALUES SUGGESTED WITH THE CREATED ACCOUNT)*
```
    Add this entry into your DNS records:

    Please be aware that DNS changes can take up to 24 hours to propagate, based on your DNS service provider.
    
    Hostname: master-goggles.org
    Type:     TXT
    Value:    (COPY line below)
    
    v=spf1 include:sparkpostmail.com ~all
```
------8<-------[DKIM additional record]
*(USE THE VALUES SUGGESTED WITH THE CREATED ACCOUNT)*
```
    Add this entry into your DNS records.
    
    Please be aware that DNS changes can take up to 24 hours to propagate, based on your DNS service provider.
    
    Hostname: <WHATEVER_THE_NEW_ACCOUNT_RETURNS>
    Type:     TXT
    Value:    (COPY line below)
    
    v=DKIM1; k=rsa; h=sha256 p=<WHATEVER_THE_NEW_ACCOUNT_RETURNS>
```
------8<-------


#### Case 2: port 25 _allowed_

2. _(Case #2)_ If the outgoing traffic to port 25 is **allowed**, standard Postfix config applies (see below).

Configure Mail server name in: (in this case, "master-goggles.org")

    $ vi /etc/mailname


If already or previously installed, simply re-configure Postfix with:

    $ sudo dpkg-reconfigure postfix


Fine-tune Postfix configuration:

    $ vi /etc/postfix/main.cf



#### Resulting config files:

1. _(Case #1)_ Resulting edited file (_Sparkpost.com_ config):

-------8<-------- _[YET TO BE VERIFIED]_
```
    # Debian specific:  Specifying a file name will cause the first
    # line of that file to be used as the name.  The Debian default
    # is /etc/mailname.
    myorigin = /etc/mailname

    smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
    biff = no

    # appending .domain is the MUA's job.
    append_dot_mydomain = no

    # Uncomment the next line to generate "delayed mail" warnings
    #delay_warning_time = 4h

    readme_directory = no

    # TLS parameters
    smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
    smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
    smtpd_use_tls=yes
    smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
    smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

    smtp_generic_maps = hash:/etc/postfix/generic

    # See /usr/share/doc/postfix/TLS_README.gz in the postfix-doc package for
    # information on enabling SSL in the smtp client.

    smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
    myhostname = master-goggles.org
    alias_maps = hash:/etc/aliases
    alias_database = hash:/etc/aliases
    mydestination = master-goggles.org, localhost.master-goggles.org, , localhost

    smtp_sasl_auth_enable = yes

    smtp_sasl_password_maps = static:SMTP_Injection:<WHATEVER_THE_NEW_ACCOUNT_RETURNS>
    relayhost = [smtp.sparkpostmail.com]:587
    smtp_sasl_security_options = noanonymous
    smtp_tls_security_level = encrypt
    header_size_limit = 4096000
    
    mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
    mailbox_size_limit = 0
    recipient_delimiter = +
    inet_interfaces = all
    inet_protocols = all
```
-------8<--------


2. _(Case #2)_ Resulting edited file (_"usual"_ config, end snippet):

-------8<-------- _[YET TO BE VERIFIED]_
```
    # [...]
    
    smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
    myhostname = master-goggles.org
    alias_maps = hash:/etc/aliases
    alias_database = hash:/etc/aliases
    myorigin = /etc/mailname
    mydestination = master-goggles.org, localhost.master-goggles.org, , localhost
    relayhost =
    mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
    mailbox_size_limit = 0
    recipient_delimiter = +
    inet_interfaces = all
    inet_protocols = all
```
-------8<--------

Change the default banner:

    $ postconf -e myhostname=master-goggles.org


Edit aliases to allow local mail forwarding:

    $ vi /etc/aliases


----8<----

    # See man 5 aliases for format
    postmaster:    root
    abuse:         root
    root:          info@master-goggles.org
----8<----

Re-read the alias map:

    $ newaliases


Add from the shell the required SMTP generic maps (line `smtp_generic_maps = hash:/etc/postfix/generic` in `main.cnf`) and restart the Postfix server:

    $ echo 'www-data    do-not-reply@master-goggles.org' >> /etc/postfix/generic
    $ echo 'root        do-not-reply@master-goggles.org' >> /etc/postfix/generic
    $ postmap /etc/postfix/generic
    $ service postfix restart


Test the outgoing mailer:

    $ echo "This is the body of the email" | mail -s "This is the subject line" steve.alloro@gmail.com


Check the mail log for possible errors:

    $ tail /var/log/mail.log


