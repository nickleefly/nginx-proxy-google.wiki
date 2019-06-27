## ACME certificate
```
export CF_Key="sdfsdfsdfljlbjkljlkjsdfoiwje"
export CF_Email="xxxx@sss.com"
~/.acme.sh/acme.sh --issue -d 'example.com' -d '*.example.com' --dns dns_cf -k ec-256
~/.acme.sh/acme.sh --issue --dns dns_cf -d subdomain.example.com
```

## docker-compose.yaml

```
version: '3'

services:
  nginx:
    image: nickleefly/nginx-proxy-google
    restart: unless-stopped
    volumes:
      - ./conf:/etc/nginx/conf.d
      - /home/nickleefly/.acme.sh:/etc/nginx/acme
    ports:
      - "80:80"
      - "443:443"
```
