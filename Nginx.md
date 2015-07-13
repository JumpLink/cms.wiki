        server {
                listen x.x.x.x:80;

                root /home/cms/cms;

                server_name cms.nvc cms.ffcux;

                location ~ ^/ {
                        client_max_body_size 500M;
                        proxy_pass http://127.0.0.1:1327;
                        proxy_http_version 1.1;
                        proxy_set_header Upgrade $http_upgrade;
                        proxy_set_header Connection "upgrade";
                        proxy_set_header Host $host;
                }
        }
