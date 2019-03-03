# Identification

TCP/UDP 69

`nmap -p 69`

Trivial File Transfer Protocol (TFTP)

Used for transferring files

Often used by network devices, VOIP devices etc 

# Known Weaknesses

- No login or access control

- Unencrypted

- Weaknesses in TFTP client

  

## TFTP Brute Force

`use auxiliary/scanner/tftp/tftpbrute`

This will brute force filenames on a TFTP server



## Cisco Post Exploitation Command

`copy running-config tftp`

If you're on a cisco box and want to review the config. 