### Installation
`git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt` <- Actually its https://github.com/certbot/certbot

`letsencrypt-auto --help all` <- Interactively generates SSL certificates on computer that has the apache server for web site

Outputs...

    Saving debug log to /var/log/letsencrypt/letsencrypt.log
    -------------------------------------------------------------------------------
    Found the following certs:
      Certificate Name: defender.red
        Domains: defender.red mail.defender.red www.defender.red
        Expiry Date: 2018-06-03 00:26:40+00:00 (VALID: 89 days)
        Certificate Path: /etc/letsencrypt/live/defender.red/fullchain.pem
        Private Key Path: /etc/letsencrypt/live/defender.red/privkey.pem
    -------------------------------------------------------------------------------

Note: I ran `./letsencrypt-auto --help all` a month later and it upgraded certbot-auto

### Manually update certificates
    cd /opt/letsencrypt
    ./letsencrypt-auto --apache -d defender.red -d www.defender.red -d mail.defender.red -d auth.defender.red
    ./letsencrypt-auto --apache -d stupidityfirst.com -d www.stupidityfirst.com 
    cd /opt/letsencrypt
    ./letsencrypt-auto renew

### Cron job that will update as required, when cert is less than 30 days left  it will renew otherwise it will not update

`05 08 * * 2 /opt/letsencrypt/letsencrypt-auto renew`

Run mine weekly so it has 4 chances to renew 

Output when you renew and its "not time"

    12:11:31 root@:/opt/letsencrypt# /opt/letsencrypt/letsencrypt-auto renew
    Saving debug log to /var/log/letsencrypt/letsencrypt.log

    -------------------------------------------------------------------------------
    Processing /etc/letsencrypt/renewal/stupidityfirst.com.conf
    -------------------------------------------------------------------------------
    Cert not yet due for renewal

    -------------------------------------------------------------------------------
    Processing /etc/letsencrypt/renewal/defender.red.conf
    -------------------------------------------------------------------------------
    Cert not yet due for renewal

    -------------------------------------------------------------------------------

    The following certs are not due for renewal yet:
      /etc/letsencrypt/live/stupidityfirst.com/fullchain.pem expires on 2018-06-03 (skipped)
      /etc/letsencrypt/live/defender.red/fullchain.pem expires on 2018-06-03 (skipped)
    No renewals were attempted.
    -------------------------------------------------------------------------------
    12:11:56 root@:/opt/letsencrypt#

