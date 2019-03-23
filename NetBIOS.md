# NetBIOS

Putthing these notes here instead of in with SMB

- UDP/137 Name Service
- UDP/138 Datagram Service
- TCP/139 Session Service

## NetBIOS Service Codes

```reStructuredText
Name			Number		Type		Usage
=========================================================================
<computername>	00		U		Workstation Service
<computername>	01		U		Messenger Service
<\\_MSBROWSE_>	01		G		Master Browser
<computername>	03		U		Messenger Service
<computername>	06		U		RAS Server Service
<computername>	1F		U		NetDDE Service
<computername>	20		U		File Server Service
<computername>	21		U		RAS Client Service
<computername>	22		U		Exchange Interchange 
<computername>	23		U		Exchange Store
<computername>	24		U		Exchange Directory
<computername>	30		U		Modem Sharing Server Service
<computername>	31		U		Modem Sharing Client Service
<computername>	43		U		SMS Client Remote Control
<computername>	44		U		SMS Admin Remote Control Tool
<computername>	45		U		SMS Client Remote Chat
<computername>	46		U		SMS Client Remote Transfer
<computername>	4C		U		DEC Pathworks TCPIP Service
<computername>	52		U		DEC Pathworks TCPIP Service
<computername>	87		U		Exchange MTA
<computername>	6A		U		Exchange IMC
<computername>	BE		U		Network Monitor Agent
<computername>	BF		U		Network Monitor Apps
<username>	03		U		Messenger Service
<domain>	00		G		Domain Name
<domain>	1B		U		Domain Master Browser
<domain>	1C		G		Domain Controllers
<domain>	1D		U 		Master Browser
<domain>	1E		G		Browser Service Elections
<INet~Services>	1C		G		Internet Information Server
<IS~Computer_name> 00		U		Internet Information Server
<computername>	[2B]		U		Lotus Notes Server
IRISMULTICAST	[2F]		G		Lotus Notes
IRISNAMESERVER	[33]		G		Lotus Notes
Forte_$ND800ZA	[20]		U		DCA Irmalan Gateway Service
```



## Weaknesses

- Enumerate information 

### NBTstat

```
nbtstat -A IPADDRESS

```

Useful switches:

```
-a Lists the remote computers name table given it's hostname
-A lists the remote computers name table given it's IP
-c Lists the remote name cache including the IP
-n Lists locatl NetBIOS names
-S Lists sessions table 
```

### NMBLookup

```
nmblookup -A ipaddress
```



### NBTScan

- Can be used to scan a whole network

```
nbtscan -v IPADDRESS-IPADDRESS
```

### List Open Shares

```
net view \\IPAddress

```

### Map a Share

```
net use R:\\IPADDRESS\C
```

### IPC$ Null

```
net use \\IPAddress\ipc$ "" /user:""
```

