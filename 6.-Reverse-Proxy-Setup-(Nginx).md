When deploying the the application, it is recommended to use a reverse Proxy to manage incoming traffic as well as providing a secure connection for the application via tls.

You may use any rProxy available, however only Nginx has been tested and used during development. In the following sections a short summary will be provided on how to set up an rProxy for the use with Th1nk.

1. **TLS:** Install SSL certificates (`ssl_certificate`, `ssl_certificate_key`).
2. **Forwarding:** Forward secure external traffic (e.g., port `8090`) to the application's internal port (`8080`).

<!-- end list -->

```nginx
# Backend
server {
  listen       8090 ssl;
  listen       [::]:8090 ssl;
  http2        on;
  server_name  th1nk.example.com; # Update this

  client_max_body_size 200M;

  location / {
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Port 8090;
    proxy_pass http://127.0.0.1:8080;
  }
  
  ssl_certificate "/path/to/fullchain.pem"; # Update this
  ssl_certificate_key "/path/to/privkey.pem"; # Update this
  ssl_session_cache shared:SSL:1m;
  ssl_session_timeout  10m;
  ssl_ciphers PROFILE=SYSTEM;
  ssl_prefer_server_ciphers on;

  # Load configuration files for the default server block.
  include /etc/nginx/default.d/*.conf;
}
```

This server block is configured to receive an `https` request on port `8090` and will forward it to the locally hosted app on port `8080`.

Please notice, that you need to update the paths to your ssl keys as well as the server name. You may also change the ports to anything that you like. Just make sure to open the correct port (in this case `8090`) in the firewall.