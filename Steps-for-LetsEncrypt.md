1. (Skip when turning a non HTTPS domain to LetsEncrypt) **On the server**, comment out all SSL-reliant stuff.
  Yes, ALL the SSL stuff. The whole https server block.
2. **On the server**, add the following to your port 80 nginx config:
```
include snippets/letsencrypt.conf;
```
3. Add the site to the `letsencrypt.yml` list (make sure the others are commented, ask @silox for more information)
4. Run `nginx -t && service nginx reload`
5. Uncomment the `ansible_letsencrypt` role
6. Run ansible 
7. Copy relevant parts from an already converted website (check Saruman for example)
   The `include snippets/letsencrypt.conf;` should also be moved to the https block.
8. Change the domain in the `ssl_certificate` and `ssl_certificate_key` option
9. Also uncomment `nginx_config` from `king.yml` (the playbook)
10. Run Ansible again to fix the Nginx config

I realise that this isn't the nicest way to do it as you have to run it twice, but it has a good reason: the role checks a subdirectory on your website for a hash it placed there to confirm that you actually own the website. For that to work, the location from step 1 has to be on the server yet, but we can't yet include the full SSL options to the nginx config as the key is not there, and nginx wouldn't want to restart.