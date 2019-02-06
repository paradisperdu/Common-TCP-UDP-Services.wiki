# FTP

File Transfer Protocol

## Identification

`nmap -p 21`

## Common Weaknesses
* Unencrypted
* Anonymous Login
* FTP Banner Version Disclosure

## Common Attacks

### Anonymous Login

If enabled anyone can connect with FTP and login to the server 

**Metasploit **

`use auxiliary/scanner/ftp/anonymous`

### FTP Banner Enumeration

Banner Grab > Research Software Version > Vulnerability?

**Metasploit**

`use auxiliary/scanner/ftp/ftp_version`

### Brute Force Login

Brute force username/passwords

**Metasploit**

`use auxiliary/scanner/ftp/ftp_login`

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
