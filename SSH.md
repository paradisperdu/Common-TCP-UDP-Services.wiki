SSH 

* Secure Client Protocol
* Encrypts data transmission
* Offers different authentication methods

## Identification

`nmap -p 22 `
`auxiliary/scanner/ssh/ssh_version`

## Common Weaknesses

### Banner Grabbing

`ssh -v `
`auxiliary/scanner/ssh/ssh_version`

### Vulnerable software version

Review banner version > Look for exploits 

### SSHv1
* CVE-2001-1473

## Common Attacks

### Password Brute Force 

`use auxiliary/scanner/ssh/ssh_login`

`hydra -l {user} -P {password List} {ip} ssh`

`ncrack -p 222 --user {user} -P {wordlist} {ip}`

`medusa -u {user} -P {wordlist} -h {ip} -M ssh`

## SSH Key Generation

`ssh-keygen`

Keys are stored in ~/.ssh directory with the filenames id_rsa and id_rsa.pub
Store public key in ~/.ssh/authorized_keys

## Useful SSH Commands

| Command   | Description  |
| ------------- | ------------- |
| `ssh user@hostname` |  Standard login |
| `ssh -p {port} user@hostname`  | Login with a non default port   |
| `ssh -o "PubKeyAuthentication no" username@hostname` | Login but ignore any saved keys |
| `ssh -i identity.pem username@hostname` |  Login with a pem file |
| `ssh -L localport:localhost:remoteport username@hostname` | Local port forwarding  |
| `ssh -R remoteport:localhost:localport username@hostname` |  Remote port forwarding  |

## Tools

* SSH
* Putty
* Metasploit
* Hydra
* Ncrack
* Medusa

