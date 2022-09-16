The project makes http requests and websocket requests. We run these behind a reverse proxy (nginx).

nginx configuration (currently proxying http but exposing ws directly):
```
server {
    listen 80;
    server_name example.com;

    location / {
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host $host;

      proxy_pass http://localhost:8080;

      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
    }
  }
```

ufw configuration:
```
To                         Action      From
--                         ------      ----          
Nginx Full                 ALLOW       Anywhere                                            
8080                       ALLOW       Anywhere                  
8081                       ALLOW       Anywhere                  
Nginx Full (v6)            ALLOW       Anywhere (v6)                       
32001 (v6)                 ALLOW       Anywhere (v6)             
8080 (v6)                  ALLOW       Anywhere (v6)             
8081 (v6)                  ALLOW       Anywhere (v6)  
```