
# Update System Repositories and Update System
    sudo apt update && sudo apt upgrade

# Install Network Commands
    # Install ping
    sudo apt install iputils-ping
    # Install traceroute
    sudo apt install traceroute
    # Install TCPdump
    sudo apt install tcpdump

# [4 Ways to Find Out What Ports Are Listening (open)](https://www.tecmint.com/find-listening-ports-linux/) ([netstat, ss, Nmap, lsof](https://blog.sedicomm.com/2019/02/27/4-sposoba-uznat-kakie-porty-proslushivayutsya-v-linux/))
#### Using Netstat Command
    sudo netstat -tulpan
    sudo netstat -tulpan | grep "ssh"
    sudo netstat -lntup | grep ":80"
Flags (options):
* **-t** - shows all TCP connections
* **-u** - displays all UDP connections
* **-l** - tells netstat to print all listening sockets (IP-address:port)
* **-p** - enables printing of application/program name listening on the port
* **-a** - display all sockets (default: connected)
* **-n** - print numeric values rather than service names

#### Using ss Command
    sudo ss -lntu

#### Using Nmap Command
    sudo nmap -n -PN -sT -sU -p- localhost

#### Using lsof Command
Querying open ports by using [lsof command](https://www.tecmint.com/10-lsof-command-examples-in-linux/), which is used to list open files in Linux. Since [everything is a file in Unix/Linux](https://www.tecmint.com/explanation-of-everything-is-a-file-and-types-of-files-in-linux/), an open file may be a stream or a network file.

    sudo lsof -i


# Iptables – Linux Kernel Firewall (iptables -h)
#### List the rules in a chain or all chains
    # -L List the rules
    sudo iptables [-t table] -L [chain [rulenum]] -n -v --line-numbers
    sudo iptables -t nat -L POSTROUTING -v --line-numbers
    # -S Print the rules, it allows to make backup
    sudo iptables -S [chain [rulenum]]

#### Example of /etc/iptables/rules.v4
    *filter
    # Allow all loopback (lo0) traffic and reject traffic to localhost that does not originate from lo0.
    -A INPUT -i lo -j ACCEPT
    -A INPUT ! -i lo -s 127.0.0.0/8 -j REJECT
    # Allow ping.
    -A INPUT -p icmp -m state --state NEW --icmp-type 8 -j ACCEPT
    # Allow SSH connections.
    -A INPUT -p tcp --dport 22 -m state --state NEW -j ACCEPT
    # Allow HTTP and HTTPS connections from anywhere (the normal ports for web servers).
    -A INPUT -p tcp --dport 80 -m state --state NEW -j ACCEPT
    -A INPUT -p tcp --dport 443 -m state --state NEW -j ACCEPT
    # Allow inbound traffic from established connections. This includes ICMP error returns.
    -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    # Log what was incoming but denied (optional but useful).
    -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables_INPUT_denied: " --log-level 7
    # Reject all other inbound.
    -A INPUT -j REJECT

    # Log any traffic that was sent to you for forwarding (optional but useful).
    -A FORWARD -m limit --limit 5/min -j LOG --log-prefix "iptables_FORWARD_denied: " --log-level 7
    # Reject all traffic forwarding.
    -A FORWARD -j REJECT
    COMMIT

For example of **/etc/iptables/rules.v6** see [Базовая настройка безопасности Linux-систем](https://oblako.kz/help/linux/security-linux)

#### -A - Append to chain, options must be in this order:
    sudo iptables -A <chain> -i <interface> -p <protocol (tcp/udp) > -s <source> --dport <port>  -j <target>

#### -I - Insert rules to INPUT chain
    # Enabling Traffic on Localhost, Insert to position 1 of INPUT chain
    sudo iptables -I INPUT 1 -i lo -j ACCEPT
    # Insert 2 rules to position 15 and 16 to enable PPTP VPN
    sudo iptables -I INPUT 15 -p gre -j ACCEPT
    sudo iptables -I INPUT 16 -p tcp --dport 1723 -j ACCEPT

#### -D - Delete rule 15 from INPUT chain
    sudo iptables -D INPUT 15

#### Backup, Save, Restore iptable
    # /etc/iptables/rules.v4 - load when system start
    # Backup
    sudo iptables-save > /tmp/current.rules 
    # Save (use one of commands)    
    iptables-save > /etc/iptables/rules.v4 
    netfilter-persistent save
    # Restore
    sudo iptables-restore < /etc/iptables/rules.v4  # if you not use save commands
    sudo iptables-restore < /tmp/current.rules  # from backup

#### Port Forwarding
    # Routes all traffic that comes to the port 442 to 22. Now ssh connection can come from both port 22 and 422.
    iptables -t nat -A PREROUTING -p tcp -d 192.168.102.37 --dport 422 -j DNAT --to 192.168.102.37:22

    ## Configuring the Firewall to Forward Port 8080 to Port 80
    # Adding Forwarding Rules to the Basic Firewall
    sudo iptables -A FORWARD -i <IN_IFACE> -o <OUT_IFACE> -d <TARGET_IP>/32 -p tcp --syn --dport 80 -m conntrack --ctstate NEW -j ACCEPT
    sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    # Adding the NAT Rules to Direct Packets Correctly
    sudo iptables -t nat -A PREROUTING -i <IN_IFACE> -d <LOCAL_SERVER_IP> -p tcp --dport 8080 -j DNAT --to-destination <TARGET_IP>:80
    sudo iptables -t nat -A POSTROUTING -o <OUT_IFACE> -p tcp --dport 80 -d <TARGET_IP> -j SNAT --to-source <LOCAL_SERVER_IP>


* [How To Forward Ports through a Linux Gateway with Iptables](https://www.digitalocean.com/community/tutorials/how-to-forward-ports-through-a-linux-gateway-with-iptables)

#### [Testing your Firewall](https://webguy.vip/example-of-iptables/)
    # Use the telnet/curl command to see if firewall allows to connect to port 80:
    telnet www.cyberciti.biz 80
    curl --connect-timeout 5 <ip_or_domain:port>
    # You can use nmap to probe your own server using the following syntax:
    nmap -sS -p 80 www.cyberciti.biz

    # For iptable logging `rsyslog` should be installed
    sudo apt install rsyslog
    # By default, iptables logs are sent to the kernel’s message buffer.
    # To enable log to `iptables.log` file add line to configuration file /etc/rsyslog.conf
    kern.* /var/log/iptables.log

* [How to Log Linux IPTables Firewall Dropped Packets to a Log File](https://www.thegeekstuff.com/2012/08/iptables-log-packets/)
* [How To Test your Firewall Configuration with Nmap and Tcpdump](https://www.digitalocean.com/community/tutorials/how-to-test-your-firewall-configuration-with-nmap-and-tcpdump)

#### More information about **iptables**
    # See the manual page
    man iptables
    # See the help using
    iptables -h
    # To see help with specific commands and targets/match
    iptables -j DROP -h
    iptables -m mark -h

* [Iptables Tutorial – Securing Ubuntu VPS with Linux Firewall](https://www.hostinger.com/tutorials/iptables-tutorial#:~:text=3%20%E2%80%93%20Persisting%20Changes-,What%20is%20Iptables%2C%20and%20How%20Does%20It%20Work%3F,incoming%20and%20outgoing%20data%20packets.) - Installing Iptables, Defining Chain Rules, Persisting Changes

* [The Beginner’s Guide to iptables, the Linux Firewall](https://www.howtogeek.com/177621/the-beginners-guide-to-iptables-the-linux-firewall/) - Policy Chain Default Behavior
* [Iptables Tutorial: Ultimate Guide to Linux Firewall](https://phoenixnap.com/kb/iptables-tutorial-linux-firewall) - Default Tables and Chains, Targets
* [How iptables tables and chains are traversed](https://unix.stackexchange.com/questions/189905/how-iptables-tables-and-chains-are-traversed) - iptables workflow
* [25 Most Frequently Used Linux IPTables Rules Examples](https://www.thegeekstuff.com/2011/06/iptables-rules-examples/)
* [ВЫХОД В ИНТЕРНЕТ ЧЕРЕЗ ДОМАШНИЙ МАРШРУТИЗАТОР И VPN](https://vpnki.ru/blog-doit/default-route)
