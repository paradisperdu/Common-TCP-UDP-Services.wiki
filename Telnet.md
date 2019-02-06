* Insecure Client Protocol
* No Encryption
* Some implementations have no authentication
* Vulnerabilities in telnet daemons 

## Identification
nmap -p 23

auxiliary/scanner/telnet/telnet_version

## Common Attacks

### Password Brute Force

`use auxiliary/scanner/telnet/telnet_login`

`hydra -l {user} -P {password List} {ip} telnet`

## Tools

* Telnet
* Metasploit
* Hydra 