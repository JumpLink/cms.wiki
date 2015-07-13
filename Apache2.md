        <VirtualHost *:80>
                ServerAdmin info@jumplink.eu
                ServerName cms.nvc
                ServerAlias cms.bugwelder cms.ffcux cms.jumplink

                RewriteEngine On
                RewriteCond %{REQUEST_URI}  ^/socket.io            [NC]
                RewriteCond %{QUERY_STRING} transport=websocket    [NC]
                RewriteRule /(.*)           ws://localhost:1337/$1 [P,L]

                ProxyPass / http://localhost:1337/
                ProxyPassReverse / http://localhost:1337/
                ProxyPreserveHost On
        </VirtualHost>
