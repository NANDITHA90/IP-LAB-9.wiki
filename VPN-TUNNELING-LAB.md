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



