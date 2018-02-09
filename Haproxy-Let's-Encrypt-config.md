Our SSL certificate comes from [Let's Encrypt](https://letsencrypt.org/). The frontend to our application server is Haproxy, which is configured to know where to find the certificate.

The Haproxy configuration can be found at `/etc/haproxy/haproxy.cfg`.

The pieces of the certificate can be found at `/etc/letsencrypt/live/<env>.cjworkbench.org`. The renewal configuration can be found at `/etc/letsencrypt/renewal/<env>.cjworkbench.org.conf`

A cronjob attempts to renew the certificate and restarts haproxy every day at 2:30 am UTC (6:30 pm Pacfic). The script the cronjob attempts to run is located at `/usr/local/bin/renew.sh` and is linked in the `cjworkbench-docker` folder of the machine.

This configuration was copied from `https://www.digitalocean.com/community/tutorials/how-to-secure-haproxy-with-let-s-encrypt-on-centos-7`.