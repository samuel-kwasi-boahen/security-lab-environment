# Network Reference

Reference sheet covering addressing, ports and name resolution.

## IP addressing
| Type | Description | Example range |
|---|---|---|
| Private | my own address used by only me. Like my room number in a house. Only people inside the house use it | 192.168.0.0 to 192.168.255.255 |
| Public | It's like the street address of the whole house. The outside world sees it | Assigned by the internet provider |

## Common ports
| Port | Service | Secure? |
|---|---|---|
| 22 | SSH | Yes |
| 23 | Telnet | No |
| 80 | HTTP | No |
| 443 | HTTPS | Yes |

## DNS
Is the internet's directory system that translates human readable domain names like google.com into numeric IP addresses that computers use to route trafic.
## Command reference
| Command | Purpose | What I observed |
|---|---|---|
| ipconfig | Shows network settings | Connected over Ethernet. Private IPv4 address in the 192.168.x range, with a default gateway |
| nslookup | Resolves a name to an address | google.com resolved to 2a00:1450:4009:c0b::71
          2a00:1450:4009:c0b::8b
          2a00:1450:4009:c0b::8a
          2a00:1450:4009:c0b::64
          142.251.209.142 addresses, showing the name-to-number lookup DNS performs.] |
| ping | Tests reachability and response time |  Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 175ms, Maximum = 215ms, Average = 190ms |
| tracert | Shows the route to a destination | Reached the destination in 24 hops. Hop 1 is the local router. Some hops showed timeouts. |
## Command output (addresses redacted)

### ipconfig
![Output of ipconfig with addresses redacted](images/ipconfig.png)

### nslookup
![Output of nslookup resolving google.com](images/nslookup.png)

### ping
![Output of ping to google.com](images/ping.png)

### tracert
![Output of tracert showing the route to google.com](images/tracert.png)
