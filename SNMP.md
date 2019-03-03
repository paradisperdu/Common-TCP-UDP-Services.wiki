- Simple Network Management Protocol
- UDP/161
- Multiple versions
  - SNMPv1
  - SNMPv2c
  - SNMPv3
- Used for the management of network devices within an estate

# SNMP Weaknesses

## SNMPV1 Weaknesses

- Unencrypted 
- Default community strings are read and private
  - Easily guessed
  - Read provides access to all data in MIBs
  - Write could result in DoS, MITM of router devices 
- Brute force of SNMP community string
- Source address spoofing attacks as UDP is connectionless

## SNMPv2c Weaknesses

- Mostly same as v1
  - Unencrypted
  - Brute force community string
  - IP Spoofing 

## SNMPv3 Strengths

- User based security model providing authentication and privacy operating at the message level
- View-based access control model determining whether a given principal can access a MIB
- Transport security mode providing a method for authenticating and encrypting message over SSH or TLS

# SNMP Brute Forcing

### onesixtyone

https://github.com/trailofbits/onesixtyone

`onesixtyone -c dit.txt ipaddress`

### Metasploit

`use auxiliary/scanner/snmp/snmp_login`

### Medusa

`medusa -h ipaddress -u user -P wordlist -M snmp`

## SNMP Enumerating Information

### Metasploit

`use auxiliary/scanner/snmp/snmp_enum`

`use auxiliary/scanner/snmp/snmp_enumshares`

`use auxiliary/scanner/snmp/snmp_enumusers`

### SNMPWalk

`snmpwalk -v1 -c community ipaddress`