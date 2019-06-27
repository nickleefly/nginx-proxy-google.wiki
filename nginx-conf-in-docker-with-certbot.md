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

## g.conf

```
server {
    listen 80;
    server_name subdomain.example.com;
    server_tokens off;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name subdomain.example.com;
    server_tokens off;

    ssl_certificate /etc/nginx/acme/subdomain.example.com/subdomain.example.com.cer;
    ssl_certificate_key /etc/nginx/acme/subdomain.example.com/subdomain.example.com.key;

    resolver 8.8.8.8;
    location / {
        google on;
        google_scholar on;
        google_language zh-CN;
    }

    # block spider
    if ($http_user_agent ~* (baiduspider|360spider|haosouspider|googlebot|soso|bing|sogou|yahoo|sohu-search|yodao|YoudaoBot|robozilla|msnbot|MJ12bot|NHN|Twiceler)) {
        return  403;
    }
}
```