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

## TASK-2(a) : Name of the Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/3bbf79c3-1c19-4a1f-9567-abef6f109985)
- After entering **ip addr** :
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/4b5fa7ca-271a-43a2-8ae6-1520322b92ae)

- Changing the **tun.py** program to change the Interface Prefix to **my name**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cd96fb47-f7b2-4c3c-b189-c4c3c96babd0)
- After Changing and Saving the changes...
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/1df9bfe1-cf1d-4a55-9410-3b4a7990f496)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/57925f19-5eb5-48b1-9afe-67d629b6aab5)


## TASK-2(b) : Set Up the TUN Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/489c0401-536e-49d6-9aca-9af021a800af)
- Now, the **ip addr** has the changed configuration
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/a765280b-9fbb-47c9-b39d-340683b75798)


## TASK-2(c) : Read from the TUN Interface

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/5f406fb6-d33c-4a12-9b67-bb543d826023)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/5d61e9bd-7d24-4fcb-a817-f6cbbfcbcce9)
- And, when the code is changed again...
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f8a2fd36-271c-427c-aed0-47d56d4e4037)
- First, On Host-U, we ping a host in the 192.168.53.0/24 network. Specifically, we ping the 192.168.53.5 network. As the interface is not yet configured to get a reply back, we can see that packets were not received back. However, being in the same LAN network, the packets get sent successfully.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/c5f5fc91-24d9-49b2-9fd5-ca306659a524)
- On Host U, ping a host in the internal network 192.168.60.0/24 
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/e8032e00-29d4-4cef-a4de-f80a072fa917)
- Now, on Host U, we ping a host in the internal network 192.168.60.0/24. Specifically, we ping the 192.168.60.5 network. Similar to before, we can see that no packets are received. 


## TASK-2(d) : Writing to the TUN Interface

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

- Making changes in the **tun_server.py**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/1cb63c30-bc6d-4a3c-ae14-f170ebc0a4ef)
- Modifying **tun.py** to **tun_client.py** and sending data to another computer using **UDP**.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f52c43d8-614f-4bf3-a2d2-9835f319e05e)

- Pinging to **192.168.53.5**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/7b25139d-e096-4a8e-ab18-100612536902)
- Checking in the **Server**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/b916968c-0b7d-44e5-bb68-b0621a9fe5ec)
- Received 2 Messages (10.9.0.5:49548 --> 0.0.0.0:9090)

- Checking with 4 Ping Request:
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/26aa9dea-919c-4fa2-ac70-5856f7318ab4)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/6dee1adf-5df8-4487-812b-140c03097417)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/a55135f5-6e72-4acc-be3a-b9742b2e1616)

**The Tunnel worked, as the (ip)packets are put inside the UDP Payload and is received by the server**

### Ultimate Goal : Access the Hosts inside private network (192.168.60.0/24)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/94dcc0ad-bb37-43c6-ac7b-20d4adf8fc24)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/d6a5ad00-d51e-453a-83ac-bd302fbd159d)



# TASK-4 : SET UP THE VPN SERVER

- Modifying the **tun_server.py** 
  - To create the TUN Interface
  - To get data from the socket interface, treat the received data as an IP Packet
  - To write the packet to the TUN Interface
 
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/22089b06-2cc6-48cb-b41b-703e74c6ea26)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f81d3e65-13a8-4242-8851-ca67dc4c66ba)

- Now, we have Configured and Created the TUN Interface, and also we can get data from the UDP Tunnel and then we get the data as a IP Packet and write the IP Packet for the interface.

- On the Client, we are adding configure and routing.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/80055a1b-8032-47bd-9e07-23b725c3a21d)

- On the Host-V side, it's Sniffing
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/7bcf2b82-d8f0-49f9-aae8-aaea005ae27e)

- Now we are pinging from **Host-U** to **192.168.60.5** and the Requests are received **via the tunnel (0.0.0.0:9090)**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/983dc268-ff11-416b-b02f-908b74a85b28)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/9a646241-cbf6-4af1-b3b2-76b8e7041439)
- We can observe in the **Host-V**, both the **Request and Reply** are processed.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/0d94e0e5-3a17-464e-ac35-46b00b9491ca)


# TASK-5 : HANDLING TRAFFIC IN BOTH DIRECTION

- Modifying the **tun_server.py** 
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/580c7c38-ecf8-4461-bad8-6ac08b8ccad3)
- Modifying the **tun_client.py**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/14e6d4aa-315b-4a29-b61d-57bc9833fdd0)

- At the **Server side**, **Sniffing**..
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/16dc02c7-f5db-40ba-8685-3bb452b1ae2a)
- While ping, we get reply from the other side too.. (Message : **2 packets received**)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/dd49a170-db50-4578-a047-e61601b95953)
- **Server Side**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cf95bc58-64ab-4a44-9005-a3ed3d94611a)

- The Packet gets Transferred from **Host-U (192.168.53.99)** to **Host-V (192.168.60.5)** in the **private network** via the **Tunnel**.

- Here, we can observe that the request is received and the reply has been sent back to the source.
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/2d42b5a6-b07e-4ff7-9bf2-77007248a6ce)

- For more Detailed Packet Flow 
  - **tun_server.py**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cfe16a74-30d2-4d22-907b-146b21c203c5)
  - **tun_client.py**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/d72df696-d7f9-4ed3-9fcf-637ee50a5399)

- **Host-U**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/fc9df895-6e7b-4df2-a10b-b495a46de398)
- **Router**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/f9023c09-a62f-4691-a099-9fed93032eb6)

- **tcpdump**
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/e42e822a-154c-4707-89ea-f45e00bd9976)

- **TELNET** Command
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/ca24f3b2-79ed-48ae-a826-5d299b2d4925)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/2343e3f1-e3ec-4ce3-9402-a2cf95a3ce23)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/6a4e4140-058b-4cba-868b-e4a4698040a8)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/b70e7811-9d2d-45d3-8606-43e9051817a9)

- Telnet is succeeded.

# TASK-6 : TUNNEL-BREAKING EXPERIMENT

- Stopping the experiment
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/5ac3bd6c-2b4b-4625-8595-a3c73260f514)

- The **"date"** command doesn't get typed, as we've stopped the server
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/b7c142bf-2ff0-4ceb-b818-f648bf8ce8f6)

- And once we get reconnected...
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/a6e5af34-4d19-4c09-922f-6409e8f122cd)

- The **"date"** command appears
 ![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/707a4edb-bb05-4887-90a0-f89b5bd5c3e6)



# TASK-7 :  ROUTING EXPERIMENT ON HOST-V

- To **Delete** the **DEFAULT GATEWAY** and to add new **GATEWAY**

  - Default Gateway
  ![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/b5b7fe99-031d-44e7-960c-43c4181a60bc)

  - Deleting the Default Gateway
  ![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/0dcb662d-3131-486b-9819-a3db9b70c68e)

  - Adding a new Gateway
  ![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/2b5b4a6b-67f2-4f6e-8acb-c5e5e6e20c6e)

- Closing the Component
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/6c62c925-d273-4719-959a-e7f7878974e3)
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/d2a203c6-cee4-4377-b0a3-4bfacc1a6f05)



# TASK-8 :  VPN BETWEEN PRIVATE NETWORKS

- Setting Up a new environment
![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/e1008e72-ec9f-4105-97a9-0afd9934f650)

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/c7816e55-c8aa-43c7-b48b-569798cfdde1)

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/231e450a-2272-4f88-8c29-361c4260dfa3)

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/0bd3857a-cb2d-4c4e-b714-575ed34066f3)

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/93613475-cf1a-4ce5-9060-1eda393511df)

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/361cb2f0-be63-4c12-ae6b-75fc1a322427)

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/7a7b1212-85ef-4253-9223-6f152e56a288)

- As the connection is ready, applying telnet from Host V to Host U to see a connection being established which shows the Tunnel was configured properly:

![image](https://github.com/NANDITHA90/IP-LAB-9/assets/85455463/cf441302-de81-44b4-8484-790ced5a9b31)
