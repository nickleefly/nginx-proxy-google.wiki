Welcome to the nginx-proxy-google wiki!

* [travis dockerfile](https://github.com/mattermost/mattermost-docker/blob/master/.travis.yml)
* [digitalocean nginx](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-16-04)
* [linode nginx](https://www.linode.com/docs/web-servers/nginx/how-to-configure-nginx/)
* https://www.humankode.com/ssl/how-to-set-up-free-ssl-certificates-from-lets-encrypt-using-docker-and-nginx

[Runtime privilege and Linux capabilities](https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities)

```bash
docker -it --rm image-id bash
```

```
sudo netstat -pna | grep 443
```