# Chapter 08: Deployment Strategies

> **Docker, VPS, Cloudflare Workers, production deployment**

---

## 8.1 Local Deployment

### Default Local Setup

```bash
npm install -g 9router
9router
```

Dashboard: `http://localhost:20128`
API: `http://localhost:20128/v1`

### Custom Port

```bash
PORT=3000 9router
```

---

## 8.2 Docker Deployment

### Docker Hub

```bash
docker pull decolua/9router
docker run -p 20128:20128 decolua/9router
```

### Docker Compose

```yaml
version: '3.8'
services:
  9router:
    image: decolua/9router
    ports:
      - "20128:20128"
    environment:
      - PORT=20128
      - NEXT_PUBLIC_BASE_URL=http://localhost:20128
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

### With Headroom

```yaml
version: '3.8'
services:
  9router:
    image: decolua/9router
    ports:
      - "20128:20128"
    environment:
      - PORT=20128
    depends_on:
      - headroom

  headroom:
    image: headroom-ai/proxy
    ports:
      - "8787:8787"
```

### GitHub Container Registry

```bash
docker pull ghcr.io/decolua/9router:latest
```

---

## 8.3 VPS Deployment

### Ubuntu/Debian Setup

```bash
# Node.js install
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 9Router install
npm install -g 9router

# Systemd service
sudo nano /etc/systemd/system/9router.service
```

### Systemd Service File

```ini
[Unit]
Description=9Router AI Router
After=network.target

[Service]
Type=simple
User=deploy
WorkingDirectory=/home/deploy
ExecStart=/usr/bin/9router
Restart=always
Environment=PORT=20128
Environment=HOSTNAME=0.0.0.0
Environment=NEXT_PUBLIC_BASE_URL=https://your-domain.com

[Install]
WantedBy=multi-user.target
```

### Enable & Start

```bash
sudo systemctl enable 9router
sudo systemctl start 9router
sudo systemctl status 9router
```

### Nginx Reverse Proxy

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:20128;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 8.4 Cloudflare Workers

9Router ကို Cloudflare Workers ဖြင့် deploy လုပ်နိုင်ပါသည်။

### Setup

1. Cloudflare account ဖန်တီးပါ
2. Wrangler CLI install:
   ```bash
   npm install -g wrangler
   ```
3. 9Router worker code configure လုပ်ပါ
4. Deploy:
   ```bash
   wrangler deploy
   ```

---

## 8.5 Hugging Face Spaces

Hugging Face မှာ free hosting ဖြင့် deploy လုပ်နိုင်ပါသည်:

1. Hugging Face account ဖန်တီးပါ
2. New Space ဖန်တီးပါ
3. Docker template ရွေးပါ
4. 9Router Docker image configure လုပ်ပါ
5. Deploy

---

## 8.6 Production Checklist

- [ ] `.env` file မှာ sensitive data ထားပြီး `.gitignore` ထည့်ပြီး
- [ ] Firewall rules သတ်မှတ်ပြီး
- [ ] HTTPS/SSL certificate setup လုပ်ပြီး
- [ ] Automatic restart (systemd/docker restart policy) ဖွင့်ပြီး
- [ ] Log rotation configure လုပ်ပြီး
- [ ] Monitoring/alerting setup လုပ်ပြီး
- [ ] Backup strategy ရှိပြီး

---

**ယခင် chapter:** [[Chapter-07-Advanced-Configuration]] | **နောက် chapter:** [[Chapter-09-Integration-Tips]]
