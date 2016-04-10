1. Add the following to your port 80 nginx config **ON THE SERVER**:
```
location /.well-known/acme-challenge {
  root /var/www/letsencrypt;
  try_files $uri =404;
}
```
2. Add the site to the `letsencrypt.yml` list (make sure the others are commented, ask @silox for more information)
3. Copy relevant parts from an already converted website
3. Uncomment `nginx_config` and `ansible_letsencrypt` from the `site.yml`
4. Run Ansible 

I realise that this isn't the nicest way to do it as you have to run it twice, but it has a good reason: the role checks a subdirectory on your website for a hash it placed there to confirm that you actually own the website. For that to work, the location from step 1 has to be on the server yet, but we can't yet include the full SSH options to the nginx config as the key is not there, and nginx wouldn't want to restart.