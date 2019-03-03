# Identification

TPC/UDP 53

# DNS Record Types

## Start of Authority SOA

- First record in a file
- Mandatory
- `dig soa github.com`
- The answer section will contain
  - Name - root name
  - TTL - time to live
  - Class - the class of record (IN would be internet)
  - NS - Nameserver
  - Email - email address of domain name server admin. There is no @value
  - Serial number - Shows changes made to the DNS zone in the date format YYMMDD
  - Refresh - Time in second a slave will refresh from master
  - Retry - retry value in seconds
  - Expiry - time in seconds the slave will keep a cached zone file
  - Minimum - time in seconds that the slave should cache the zone file 

## A , AAAA

- Map the host to an IPv4 or IPv6 address

## CNAME

- Defines an alias for canonical name for the server

## MX 

Defines the mail exchanges in use for the domain

## NS 

Defines the name servers used for the zone

## HINFO

Returns information about a host

## ISDN

Specifies the ISDN address for a host

## PTR 

Reverse-lookup pointer records used to look up domain names based on an IP Address

## TXT

Arbitrary non-formatted text string 

# DIG Commands

| Command                                 | Description                        |
| --------------------------------------- | ---------------------------------- |
| dig @x.x.x.x www.address.com            | Looks up an A RR                   |
| dig @x.x.x.x www.address.com +short     | Returns the IP address only        |
| dig @x.x.x.x -x x.x.x.x                 | Reverse Lookup                     |
| dig @x.x.x.x address.com mx             | Lookuup MX record                  |
| dig @x.x.x.x www.address.com +norecurse | Non recursive query (cache lookup) |
| dig AXFR yourdomain.com @address.com    | DNS Zone transfer                  |

# NSlookup Commands

| Command                                              | Description                                            |
| ---------------------------------------------------- | ------------------------------------------------------ |
| nslookup address.com                                 | Query A and PTR Records                                |
| nslookup address.com x.x.x.x                         | Query A and PTR record using a different name server   |
| nslookup -querytype=mx address.com                   | Query MX record. Replace MX with other query type      |
| nslookup set type=mx address.com                     | Another way of doing above with the interactive option |
| set debug                                            | Will return verbose information about a record         |
| nslookup -norecursive address.com                    | non recursive lookup                                   |
| nslookup recursive address.com                       | recursive lookup                                       |
| nslookup server [server] set type=any ls -d [target] | DNS zone transfer                                      |
| nslookup ipaddress                                   | reverse lookup                                         |



# Attacks

## DNZ Zone Transfer

Used by administrators to replicate DNS databases across a set of DNS servers

Uses **TCP** for transport 

```
nslookup 

\> server <DNS you are querying> 

\> set type=any

\> ls -d <target>


```

```
dig -axfr @<DNS you are querying><target> 
```

## Domain Hijacking

- Vulnerability in the domain registrar or the DNS level
- Domain name hijacked, users redirected to fake websites 

## DNS Flooding

- DDOS
- Overload the server so it cannot continue serving DNS requests

## DNS Cache Snooping

A server is vulnerable if you can make a non-recursive query to a DNS server looking for already resolved names.

First make a norecursive query of a website

`nslookup -norecursive web address`

If this comes back with no response then the address has not been resolved by the DNS server specified

To verify if norecursive is supported , use the recursive option against the same address, this will tell the DNS server to go look it up . 

`nslookup -recursive web address`

Then do the norecursive again and this time the address will be there. 

## Subdomain Enumeration

Loads of different scripts etc to help out with this

### Websites

https://dnsdumpster.com

https://crt.sh

https://censys.io

https://pentest-tools.com/information-gathering/find-subdomains-of-domain



### Tools

https://github.com/OWASP/Amass

https://github.com/darkoperator/dnsrecon

https://github.com/infosec-au/altdns

https://github.com/aboul3la/Sublist3r 

https://github.com/0xbharath/assets-from-spf

https://github.com/appsecco/the-art-of-subdomain-enumeration/blob/master/censys_subdomain_enum.py

https://github.com/appsecco/the-art-of-subdomain-enumeration/blob/master/cloudflare_subdomain_enum.py

https://github.com/appsecco/the-art-of-subdomain-enumeration/blob/master/crt_enum_psql.py

https://github.com/appsecco/the-art-of-subdomain-enumeration/blob/master/crt_enum_web.py

https://github.com/UnaPibaGeek/ctfr

https://github.com/yamakira/domains-from-csp

https://github.com/rbsec/dnscan

https://github.com/evilsocket/dnssearch

https://github.com/cakinney/domained (wrapper for multiple tools)

https://github.com/OJ/gobuster

https://github.com/subfinder/subfinder

https://bitbucket.org/LaNMaSteR53/recon-ng

