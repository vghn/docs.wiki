Look for DHCP servers in the network

```sh
sudo nmap --script broadcast-dhcp-discover -e eth0
sudo nmap --script broadcast-dhcp6-discover -e eth0
```

Look for open ports on server

```sh
sudo nmap -sT -p- 192.168.10.5
```
