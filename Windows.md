## Proxy
#### Set the environment variables
    SET http_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT
    SET http_proxy_user= (if required)
    SET http_proxy_pass= (if required)

#### How to view Internet Explorer auto-detected proxy settings
    netstat -an | find "EST"
Inspect output. Open site you have not recently visited. Run command again, looking for new connection.

# Networking Commands
## Manipulates network routing tables ([route](https://www.geeksforgeeks.org/routing-tables-in-computer-network/))
Routing is the process of transferring packets between [**DIFFERENT**](https://docs.oracle.com/cd/E36784_01/html/E37474/ipplan-43.html) subnets.
#### Prints the list of All Interfaces and the [IPv4/v6 Routing Table].
    route print 
#### Adding Static Route to the Routing Table
    route add Destination_Address MASK Subnet_Mask Gateway_IP Metric

## MAC address determination
    getmac            display the MAC address for network adapters on a system.
    ipconfig /all     (ifconfig in Unix)

## IP Forwarding (Routing)
**RRAS** (Routing and Remote Access Service) is a Microsoft API software router that lets businesses deploy VPN connections in order to provide the end-users with remote access to their organization’s network. It also lets you set up a **site-to-site VPN** connection between two servers.

### How to Enable IP Routing
1. Go to Run type "**services.msc**" without quotes
1. Search the service "**Routing and Remote Access**", it will be disable by default.
1. Right click on it and then select **Properties** and change the "**Startup Type**"
1. Now apply and press ok
1. Now right click the **Routing and Remote Access** service and press start and let the progress bar complete.
1. Now go to run and type "**cmd**" to get command prompt and type "**ipconfig /all**". and you should see this line "**IP Routing Enabled. . . . . . . . : Yes**" which will be the third line. This means Routing has been enabled.

\* [Routing and Remote Access Service (RRAS) not starting on Windows 11/10](https://www.thewindowsclub.com/routing-and-remote-access-service-rras-not-starting)

### [One more way verifying IP Forwarding settings](https://support.tetcos.com/support/solutions/articles/14000098272-how-to-enable-ip-forwarding-in-windows-for-emulation-using-netsim-#:~:text=When%20using%20Windows%20operating%20systems,computers%20rather%20than%20just%20one.)
#### Get a list of interfaces
    netsh interface ipv4 show interfaces
#### Get a list of parameters associated with interface ID
    netsh interface ipv4 show interface <if id>


***

* [Introduction to Hyper-V on Windows 10](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/about/)
* [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/ru-ru/windows/wsl/faq)