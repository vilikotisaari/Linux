markdown
# Viikko 6 – Docker ja Nginx Reverse Proxy (SearXNG)

## 1. Dockerin asennus ja SearXNG-kontin käynnistys
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker

sudo docker pull searxng/searxng:latest
sudo docker run -d --name searxng -p 8080:8080 -e SEARXNG_BASE_URL=http://195.148.22.235/ --restart unless-stopped searxng/searxng:latest
```

## 2. Nginx Reverse Proxy (`/etc/nginx/sites-available/default`)
```nginx
location /salainenhakukone {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host \$host;
    proxy_set_header Connection \$http_connection;
    proxy_set_header X-Scheme \$scheme;
    proxy_set_header X-Script-Name /salainenhakukone;
    proxy_set_header X-Real-IP \$remote_addr;
    proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
}

location /viikko6/ {
    alias /home/ubuntu/viikko6/;
    autoindex on;
}
```
### Toimivuuden testaus ja tarkistus

### Docker-kontin tila ja resurssit
```bash
sudo docker ps
sudo docker stats --no-stream
```

### Paikallisen yhteyden ja portin 8080 tarkistus
```bash
sudo ss -tulnp | grep 8080
curl -I http://127.0.0.1:8080
```

### Nginx-asetusten tarkistus ja uudelleenlataus
```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Selaimen osoitteet
* SearXNG-hakukone: http://195.148.22.235/salainenhakukone/
* Verkkosivu kuvakaappauksineen: http://195.148.22.235/viikko6/