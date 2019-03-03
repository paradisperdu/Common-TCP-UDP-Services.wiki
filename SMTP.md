# Identification

`nmap -p 25` 

# Commands

| Command  | Description                                |
| -------- | ------------------------------------------ |
| HELO     | Initiate a conversation HELO 10.10.10.1    |
| EHLO     | Initiate a conversation with Extended SMTP |
| STARTTLS | Encrypt the connection with TLS            |
| RCPT     | Recipient                                  |
| DATA     | Message Contents                           |
| RSET     | Abort                                      |
| MAIL     | Address of sender                          |
| QUIT     | Close                                      |
| HELP     | HELP                                       |
| AUTH     | Authenticate                               |
| VRY      | Verify a mailbox exists                    |
| EXPN     | Returns the delivery address of aliases    |
|          |                                            |

# Weaknesses

- Can be plain text
- SMTP Header disclosure
- Email address enumeration
- Open Relay Attacks
- Vulnerability in actual server software 

# SMTP Banner Disclosure

- Connect to service with nc or telnet
- NMAP scripts
- Metasploit smtp_enum 

# Email Address Enumeration

## Manually

- Connect to SMTP server
- Use VRFY command followed by email user name to verify if the user account exists 

## smtp-user-enum

Tool that will do this for you 

`smtp-user-enum -M VRFY -U userlist -t target`

## Metasploit

`use auxiliary/scanner/smtp/smtp_enum`

## Email Spoofing

- Connect to SMTP servie
- `HELO mailserver.com`
- `MAIL FROM: foo@bar.com`
- `RCPT TO: alpha@bar.com`
- `DATA`
- End email with a . 

# Recommendations

- Disable SMTP relay if not needed
- Enforce authentication
- Enforce TLS 
- Hide SMTP Banner
- Disable VRFY and EXPN
  - Or restrict to specific user/hosts 

