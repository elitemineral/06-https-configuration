# Настройка HTTPS для веб-сервисов

## Получение сертификата Let's Encrypt и настройка сервера

**Настройки http**

```
http {
    ...

    # Используем встроенный в angie ACME-клиент
    acme_client nipio https://acme-v02.api.letsencrypt.org/directory;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;

    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 28h;
    ssl_session_tickets on;

    ...
}
```

**Настройки сервера**

```
# Автоматическая переадресацяс HTTP на HTTPS
server {
    listen 80;
    server_name 153.51.183.109.nip.io;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    listen 443 quic reuseport;
    
    http2 on;
    http3 on;

    server_name 153.51.183.109.nip.io;

    acme nipio;
    ssl_certificate     $acme_cert_nipio;
    ssl_certificate_key $acme_cert_key_nipio;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header Alt-Svc 'h3=":443"; ma=86400';
    
    ...
}
```

## Проверка работоспособности

Проверка работоспособности сайта выполняется с помощью Qualys SSL Labs.

![ssllabs-test](ssllabs-test.png)