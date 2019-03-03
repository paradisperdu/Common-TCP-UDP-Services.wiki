File Transfer Protocol

## Identification

`nmap -p 21`

## /etc/ftpusers

This is a list of users that may not login to the server over FTP

## Common Weaknesses
* Unencrypted
* Anonymous Login
* FTP Banner Version Disclosure

## Common Attacks

### Anonymous Login

If enabled anyone can connect with FTP and login to the server 

**Metasploit**

`use auxiliary/scanner/ftp/anonymous`

### FTP Banner Enumeration

Banner Grab > Research Software Version > Vulnerability?

**Metasploit**

`use auxiliary/scanner/ftp/ftp_version`

### Brute Force Login

Brute force username/passwords

**Metasploit**

`use auxiliary/scanner/ftp/ftp_login`

### FTP Port Bounce

An FTP client issues a PORT command to the FTP server and defines what port the client will be listening on for the DATA channel connection.

Upon receipt of the PORT command , the server establishes a new TCP connection to the client using that port value. 

An attacker can use the PORT command to request access to ports indirectly through the use of the victim machine. 

The FTP server must be in passive mode. 

`PORT 10,2,0,2,4,15`

In the above command the IP address would be 10.2.0.2. 

The 4 and 15 indicate the port number. 

4 = 0x04 

15 = 0x0F

0x040F = 1039 

## Post Exploitation

| Command  | Description |
| ------------- | ------------- |
| cd  | Change Directory  |
| chmod  | Change file permissions  |
| ? | print help |
| close | terminate session |
| dir | list contents |
| get | receive a file |
| ls | list contents|
| mode | set file transfer mode|
| mput | send multiple files |
| opent | connect to a remote ftp|
| put | send a file |
| pwd | pritn working directory|


## Tools

* Metasploit
* WinSCP
* FileZilla
