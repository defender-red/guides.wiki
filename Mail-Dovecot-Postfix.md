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

