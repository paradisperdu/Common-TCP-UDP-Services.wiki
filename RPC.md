# Identification

`nmap -p 111 `

RPC services typically run on port 111.

RPC - remote procedure call. You connect to the portmpapper port and state that you want to use a specific RPC service. If that service has been registered on the host, the portmapper would reply and say which port to use. 

# Service Enumeration

Standard nmap with service detection will tell you information. 

The rpcinfo command will also return information about what services have been port mapped. 

`rpcinfo -p host`

# Weaknesses

Weaknesses will typically depend on the service that is running. 

# Common RPC Services

- mountd
- statd
- lockd
- nfs/nfsd
- ypassword
- sadmind

