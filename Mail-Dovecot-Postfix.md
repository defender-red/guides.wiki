### DNS setup for defender.red domain
    A	124.150.50.245                      <- Use ddclient to update as I don't have fixed IP
    NS	dns1.registrar-servers.com
    NS	dns2.registrar-servers.com
    MX	1	mail.defender.red
    TXT	v=spf1 ip4:124.150.0.0/16 mx ~all   <- ip4 range ensures mail not marked as spam, its address block used by my ISP

### Location of your mail

`echo $MAIL`

### Key configuration files
    /etc/postfix/master.cf
    /etc/dovecot/dovecot.conf <- file is master that chains in many files use `doveconf` command to see settings
    /etc/dovecot/conf.d/ <- This directory has lots of those configuration files 
### SSL Enabled Protocol Setting
The following file has specific configurations to my site.

/etc/dovecot/conf.d/10-ssl.conf

    ssl = yes
    ssl_protocols = !SSLv2 !SSLv3
    ssl_cert = </etc/letsencrypt/live/defender.red/fullchain.pem
    ssl_key = </etc/letsencrypt/live/defender.red/privkey.pem

### Check that email server is running SSL
`openssl s_client -connect mail.defender.red:25 -starttls smtp`

When you connect type `EHLO mail.defender.red`

Outputs...

    **EHLO mail.defender.red**
    250-mail.defender.red
    250-PIPELINING
    250-SIZE 10240000
    250-VRFY
    250-ETRN
    250-AUTH PLAIN LOGIN
    250-ENHANCEDSTATUSCODES
    250-8BITMIME
    250 DSN

Note the `250-AUTH PLAIN LOGIN` entry




