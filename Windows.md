## Proxy
#### Set the environment variables
    SET http_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT
    SET http_proxy_user= (if required)
    SET http_proxy_pass= (if required)

#### How to view Internet Explorer auto-detected proxy settings
    netstat -an | find "EST"
Inspect output. Open site you have not recently visited. Run command again, looking for new connection.

## Manipulates network routing tables ([route](https://www.geeksforgeeks.org/routing-tables-in-computer-network/))
    route print 
Prints the list of All Interfaces and the [IPv4/v6 Routing Table].
#### Adding Static Route to the Routing Table
    route add Destination_Address MASK Subnet_Mask Gateway_IP Metric

## MAC address determination
    getmac            display the MAC address for network adapters on a system.
    ipconfig /all     (ifconfig in Unix)