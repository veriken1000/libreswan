# Use Libreswan's built-in NFLOG support
Libreswan supports an nflog parameter in its connection configuration.

For example:
```sh
conn telco-smpp
    left=YOUR_LOCAL_PUBLIC_IP
    right=TELCO_PUBLIC_IP

    leftsubnet=YOUR_LOCAL_SUBNET
    rightsubnet=TELCO_REMOTE_SUBNET

    authby=secret
    auto=start

    nflog=5
    ```
This enables Libreswan's own pre-encryption and post-decryption packet logging using NFLOG group 5.

You can capture with:
```sh
tcpdump -ni nflog:5 -s 0 -w /tmp/libreswan-smpp.pcap
```
This is a useful alternative to maintaining separate custom firewall capture rules. However, enabling it requires updating and activating the relevant VPN connection configuration. Plan that change carefully because reactivating the tunnel can interrupt production connectivity. 
libreswan.org+1

8. One additional test I want you to perform
Since you already see the TCP handshake, I want to establish whether Kannel is actually transmitting application data.

Run:
```sh
tcpdump -ni any -nn -s 0 \
'host 10.20.30.40 and tcp port 2775'
```
Look at the TCP packets after the handshake.
- [S] means SYN.
- [S.] means SYN-ACK.
- [.] means ACK.
- [P.] generally indicates TCP data being pushed.
- [F.] indicates connection closure.
- [R.] indicates connection reset.
If the TCP connection establishes but there are no data-bearing packets, investigate Kannel's connection and bind process before blaming IPsec.

My recommendation: Start with the separate NFLOG captures (groups 5 and 6). They will give you the clearest evidence of what Kannel sends and what the SMSC returns without changing your existing VPN architecture.

For reference, the official documentation is available here:
- Libreswan IPsec configuration and NFLOG documentation
- Wireshark SMPP protocol documentation
- Red Hat IPsec packet-capture guidance
The key objective is to answer one question: Is Kannel sending bind_transceiver, and if so, what is the SMSC returning? Once we establish that, we can narrow the binding failure down to Kannel, IPsec/network connectivity, or the telecom SMSC.
