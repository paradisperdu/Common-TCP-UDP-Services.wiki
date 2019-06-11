# UDP/500 IKE

- Internet Key Exchange
- Two phases
  - 1 - Establishes the secure channel
  - 2 - Transmits encrypted data over the channel
- Phase 1 has two modes
  - Main
  - Aggressive (bad)

## Main Mode

- PSK hash is encrypted 
- Uses a 6 way handshake

## Aggressive Mode 

- In aggressive mode the authentication hash is based on a Pre Shared Key (PSK)
- The PSK is transmitted as a response to the initial packet 
- The hash is not encrypted
- Capture the packets, then dictionary attack the hash to recover the PSK

## Tools

### Ike-Scan

- ike-scan
  - <https://github.com/royhills/ike-scan> 

`ike-scan IPAddress -M -A --id=noid` -P

- Need to provide a random group name 
- You will get the hash_r back 
-  use psk-crack to try and crack the PSK
  - Or use hashcat etc 

#### CISCO VPNS

- With Cisco VPN you need to provide a correct ID to get a crackable HASH_R

- Can try and enumerate the group name uses Dead Peer Detection

  - If you receive a DPD response during the initial exchange on an un-patched device it indicates if the group name is correct

  - An incorrect group name does not contain the DPD payload

  - Patched versions respond to all requests with the DPD 

    - <https://github.com/SpiderLabs/groupenum>

    

### Ike-Force

<https://github.com/SpiderLabs/ikeforce>

- Find all Aggressive mode transforms

`ikeforce.py ip -a -s 1 `

- Enumerate Groups

`ikeforce.py ip -e -w groups.txt -s 1 `

- Brute Force PSK 

`ikeforce.py ip -b -i groupid -u user -k psk -w passwordlist.txt -s 1`