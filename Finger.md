# Identification

`nmap -p 79`

Finger is a simple network protocol for finding and exchanging user information. 

Server side implemented by fingerd

Client side is implemented by name and finger programs

Finger also displays the contents of .project and .plamn files in the user's home directory. 

# Weaknesses

- Sensitive information disclosure
- Username/Email Address disclosure 

# Information Disclosure 



Getting the currently logged-in users on a remote system, if possible can be done with finger: 

`finger @HOST` 

Getting specific information for a user on HOST is possible too: 

`finger testuser@HOST` 

It is also possible to get one machine to finger another: 

`finger testuser@HOST@OTHER` 

## Solaris 

On some Solaris versions you can enumerate all users with an empty GCOS field with the command:

`finger0@host`

or:

`finger 'a b c d e f g h'@host`

