## Proxy
#### Set the environment variables
    SET http_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT
    SET http_proxy_user= (if required)
    SET http_proxy_pass= (if required)

#### How to view Internet Explorer auto-detected proxy settings
    netstat -an | find "EST"
Inspect output. Open site you have not recently visited. Run command again, looking for new connection.
