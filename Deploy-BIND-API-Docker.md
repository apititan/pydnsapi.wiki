# Deploy ZeroSSL

## What is ZeroSSL or Let's Encrypt, respectively?

In the past, contacting one of the providers, sending them the necessary documentation proving domain ownership, and paying for the service were the usual steps to obtain a trustworthy SSL certificate. Today, one can obtain free certificates through automated ways using Let's Encrypt and ZeroSSL.

## SWAG docker image

Setting up a fully functional web server with automatically created and updated SSL certificates is really simple using the SWAG docker image, which is provided and maintained by LinuxServer.io. It functions essentially as a nginx web server with built-in Let's Encrypt cert validation, php7, and fail2ban (intrusion protection). It pairs best with our MariaDB docker image because it only lacks MySQL in an LEMP stack.

Learn more about SWAG docker image read it's [documents](https://docs.linuxserver.io/general/swag) 