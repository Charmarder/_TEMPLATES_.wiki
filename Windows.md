# [Chocolatey.org](https://chocolatey.org) - Package manager for Windows (`choco -?`)
```bash
:: 📦 View Installed Packages
choco list
:: 🔎 Search a Package in the Remote Repository
choco search notepadplusplus
:: ➕ Install a Package
choco install notepadplusplus -y
:: 🔄 Shows all installed packages with available updates
choco outdated
:: ⬆️ Upgrade a Specific Package
choco upgrade notepadplusplus -y
:: ♻️ Upgrade All Installed Packages
choco upgrade all -y
:: ❌ Uninstall a Package
choco uninstall notepadplusplus -y

:: 💡 -y = with auto-confirm (skip "Do you want to continue?" prompt)

:: Delete form Chocolatey without uninstall program
choco uninstall vscode --skip-autouninstaller
:: Pin a package to suppress upgrades
choco pin add -n=vscode
```
[Command Reference](https://docs.chocolatey.org/en-us/choco/commands/).


# Proxy
#### Set the environment variables
    SET http_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT
    SET http_proxy_user= (if required)
    SET http_proxy_pass= (if required)

#### How to view Internet Explorer auto-detected proxy settings
    netstat -an | find "EST"
Inspect output. Open site you have not recently visited. Run command again, looking for new connection.


# Networking Commands
[Main Commands](https://www.youtube.com/watch?v=Og3A4WCzD8Y&ab_channel=PLCGurus.NET) 
[[ipconfig](https://youtu.be/Og3A4WCzD8Y?t=206), 
[ping](https://youtu.be/Og3A4WCzD8Y?t=443), 
[arp](https://youtu.be/Og3A4WCzD8Y?t=666), 
[tracert](https://youtu.be/Og3A4WCzD8Y?t=878), 
[netstat](https://youtu.be/Og3A4WCzD8Y?t=1018)]

    ipconfig /?      (ifconfig in Unix) View TCP/IP configuration information
    ping /?          Check connectivity between network devices
    arp /?           (Address Resolution Protocol) View/manage local ARP cache
    tracert /?       (traceroute) View entire path a packet takes to get from one networking device to another
    netstat /?       Display TCP/IP statistics and connections (-a, -o)

## MAC address determination
    getmac            Display the MAC addresses for network adapters on a system.
    ipconfig /all     See **Physical Address** lines (ifconfig in Unix)
    arp -a            Displays the IP-to-Physical address translation ARP tables for all interfaces

## Managing Network [Routing Tables](https://www.geeksforgeeks.org/routing-tables-in-computer-network/) (route /?)
Routing is the process of transferring packets between [**DIFFERENT**](https://docs.oracle.com/cd/E36784_01/html/E37474/ipplan-43.html) subnets.
#### Prints the list of All Interfaces and the [IPv4/v6 Routing Table].
    route print 
#### Adding Static Route to the Routing Table
    route add Destination_Address MASK Subnet_Mask Gateway_IP Metric

## IP Forwarding (Routing)
IP forwarding is the function in an operating system that allows it to accept an incoming network packet on one network interface, and if the destination is on another network, to forward it there.

**RRAS** (Routing and Remote Access Service) is a Microsoft API software router that lets businesses deploy VPN connections in order to provide the end-users with remote access to their organization’s network. It also lets you set up a **site-to-site VPN** connection between two servers.

### [How to Enable IP Routing](https://www.wikihow.com/Enable-IP-Routing#Another-easier-method-for-Windows-7)
1. Go to Run type `services.msc`
1. Search the service **Routing and Remote Access**, it will be disable by default.
1. Right click on it, select **Properties** and change the "**Startup Type**"
1. Now apply and press ok
1. Now right click the **Routing and Remote Access** service and press start and let the progress bar complete.
1. Now run `ipconfig /all` command and you should see "**IP Routing Enabled. . . . . . . . : Yes**". This means Routing has been enabled.

\* [Routing and Remote Access Service (RRAS) not starting on Windows 11/10](https://www.thewindowsclub.com/routing-and-remote-access-service-rras-not-starting)

#### [One more way verifying IP Forwarding settings](https://support.tetcos.com/support/solutions/articles/14000098272-how-to-enable-ip-forwarding-in-windows-for-emulation-using-netsim-#:~:text=When%20using%20Windows%20operating%20systems,computers%20rather%20than%20just%20one.)
    :: Get a list of interfaces
    netsh interface ipv4 show interfaces
    :: Get a list of parameters associated with interface ID
    netsh interface ipv4 show interface <iface id>

## [Troubleshooting Tools](https://openvpn.net/vpn-server-resources/troubleshooting-reaching-systems-over-the-vpn-tunnel/)
* TCPdump - Linux command line tool to visualize network packets
* [WireShark](https://www.wireshark.org/) - Windows GUI tool to visualize network packets
* [Advanced IP Scanner](https://www.advanced-ip-scanner.com/) ([video](https://youtu.be/sdU1oTxPKbg)) - Reliable and free network scanner to analyze LAN

***

* [Introduction to Hyper-V on Windows 10](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/about/)
* [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/ru-ru/windows/wsl/faq)