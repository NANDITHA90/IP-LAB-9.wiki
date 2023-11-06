# TASK-1 : NETWORK SETUP


![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/14242569-aa8f-4148-9bb6-263b59870525)

### Building the environment for the lab - **dcbuild**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/39e0fa05-b907-4f70-bcc8-4878168cd7bc)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/1d5a98d4-cee0-4b95-a02c-223be2f98b84)
### Listing the **ID's** of the Container
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/c5b3200a-e34b-46bc-bfc6-aa1ba7889dd7)
### **CLIENT** - **10.9.0.5 (U-10.9.0.5)**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/4ef28cfe-6a0d-4157-b2f6-4b75f02a1a01)
### **SERVER** - **server-router (10.9.0.11-192.168.60.11)**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cc0b6a44-cf3f-4868-a9ff-fef50c5b0d40)
### **HOST** - **192.168.60.5 (V-192.168.60.5)**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/708cf14e-f474-48ef-b158-22ad2138133c)

**1)** Host U can communicate with VPN Server. (Sending 2 PING Requests)
- 2 packets transmitted, 2 received
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/edb65e3f-c92d-46ec-b5c2-677bfb009167)

**2)** VPN Server can communicate with Host V. (Sending 2 PING Requests)
- 2 packets transmitted, 2 received
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/5c81038d-ce3e-4950-8eda-7160f4719782)

**3)** Host U should not be able to communicate with Host V.
- 2 packets transmitted, 0 received 
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/3a5d362d-384d-4d8e-a302-37b97870c440)

**4)** Run tcpdump on the router, and sniff the traffic on each of the network. Show that you can capture
packets.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/768ad557-612e-49c1-85f1-72d015bd3bd4)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/0204f9a9-a06d-4c9a-bb27-924ff84c6681)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/0ddfd6f7-bb83-4d83-ac57-e888f4521b36)
- Host-V to Router
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/d27ae100-93f4-4246-ae25-665796bc86e8)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/c6ef96e2-91bb-4b5c-b9af-50d1b6a49c23)

- Host-V(192.168.60.5) to Another Private Host(192.168.60.6)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/d4016920-6c18-40b2-825c-1e96e2d305a6)


# TASK-2 : CREATE & CONFIGURE TUN INTERFACE

**1)** Creating the TUN Interface (tun.py)

```
#!/usr/bin/env python3

import fcntl
import struct
import os
import time
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN   = 0x0001
IFF_TAP   = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'tun%d', IFF_TUN | IFF_NO_PI)
ifname_bytes  = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

while True:
   time.sleep(10)
```

### TASK-2(a) : Name of the Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/3bbf79c3-1c19-4a1f-9567-abef6f109985)
- After entering **ip addr** :
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/4b5fa7ca-271a-43a2-8ae6-1520322b92ae)

- Changing the **tun.py** program to change the Interface Prefix to **my name**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cd96fb47-f7b2-4c3c-b189-c4c3c96babd0)
- After Changing and Saving the changes...
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/1df9bfe1-cf1d-4a55-9410-3b4a7990f496)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/57925f19-5eb5-48b1-9afe-67d629b6aab5)


### TASK-2(b) : Set Up the TUN Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/489c0401-536e-49d6-9aca-9af021a800af)
- Now, the **ip addr** has the changed configuration
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/a765280b-9fbb-47c9-b39d-340683b75798)


### TASK-2(c) : Read from the TUN Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/5f406fb6-d33c-4a12-9b67-bb543d826023)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/5d61e9bd-7d24-4fcb-a817-f6cbbfcbcce9)
- And, when the code is changed again...
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f8a2fd36-271c-427c-aed0-47d56d4e4037)
- First, On Host-U, we ping a host in the 192.168.53.0/24 network. Specifically, we ping the 192.168.53.5 network. As the interface is not yet configured to get a reply back, we can see that packets were not received back. However, being in the same LAN network, the packets get sent successfully.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/c5f5fc91-24d9-49b2-9fd5-ca306659a524)
- On Host U, ping a host in the internal network 192.168.60.0/24 
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/e8032e00-29d4-4cef-a4de-f80a072fa917)
- Now, on Host U, we ping a host in the internal network 192.168.60.0/24. Specifically, we ping the 192.168.60.5 network. Similar to before, we can see that no packets are received. 


### TASK-2(d) : Writing to the TUN Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/71517179-0dd6-4167-9913-78cd06362f69)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f33a07aa-2cd0-4c88-ae77-4f951b17688c)
- After Compiling...
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/e95702ba-6d3a-4909-8d4a-2dd4add4e08c)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/ef0719c9-74a0-45be-8a17-4cfad5e9529d)

- Instead of writing an IP packet to the interface, writing some arbitrary data to the interface.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f6bdd886-6292-4459-abb9-8ac1d0bf8485)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/41bff9c6-eee6-4a87-b1d0-ee136afefcb3)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/8a5cbdaf-e471-4741-a01c-1c1af10ea40e)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/9dc1a03b-9c2f-4a35-b6c5-7cc1310ab1dc)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cd7681ea-e647-496c-9a1d-8574b8138fe9)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/3b2dbbc2-80a8-4641-ba8b-86e956722519)


# TASK-3 : SEND THE IP PACKET TO VPN SERVER THROUGH A TUNNEL 