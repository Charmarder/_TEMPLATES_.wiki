
# Update System Repositories and Update System
    sudo apt update && sudo apt upgrade

# Install Network Commands
## Install ping
    sudo apt install iputils-ping
## Install traceroute
    sudo apt install traceroute
## Install TCPdump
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

# Iptables – Linux Firewall
    iptables -h
#### List the rules in a chain or all chains
    iptables -L [chain [rulenum]] -v
#### Print the rules in a chain or all chains
    iptables -S [chain [rulenum]] -v
#### Add 2 rules to position 15 and 16 for PPTP VPN
    sudo iptables -I INPUT 15 -p gre -j ACCEPT
    sudo iptables -I INPUT 16 -p tcp --dport 1723 -j ACCEPT
#### Delete rule 15 from INPUT chain
    sudo iptables -D INPUT 15
