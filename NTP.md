- UDP/123

# Weaknesses

## NTP MonList Disclosure

Identifies NTP servers which permit monlist queries and obtains recent clients list

`auxiliary/scanner/ntp/ntp_monlist`

`ntpdc -n -c monlist ipaddress`

`nmap -sU -p 123 --script=ntp-monlist`

## NTP Amplification DoS Attack

- Can be caused by the use of the monlist feature
- If the attacker spoofs the source address to be the victims address then all responses from monlist get sent to the victims adddress
  - Response data is large
    - Can result in DoS 

## NTP Mode 6

`ntpq -c -rv 'IP'`

- NTP Amplification DoS
- Send mode6 control requests to NTP server and clients
  - Responses ampliied by up to 40 times in sie
    - DOS result 

## NTP Mode 7

- Another DoS 
- PEER_LIST queries return responses larger in size than the request#
  - Distributed, reflected DoS 

`auxiliary/scanner/ntp/ntp_peer_list_dos`