<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Network Security Groups (NSGs) and Inspecting Traffic Between Azure Virtual Machines</h1>
In this tutorial, we observe various network traffic to and from Azure Virtual Machines with Wireshark as well as experiment with Network Security Groups. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Various Command-Line Tools
- Various Network Protocols (SSH, RDH, DNS, HTTP/S, ICMP)
- Wireshark (Protocol Analyzer)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)
- Ubuntu Server 20.04

<h2>High-Level Steps</h2>

- Create two virutal machines one Linux and one Windows
- Remote Desktop connect to the Windows machine and install wireshark
- Look for ICMP traffic, and then ping the Linux machine
- Edit the Linux vm's security group to disable ICMP traffic and try to ping again and observe changes
- From the Windows vm SSH into the Linux vm and look in wireshark to see the packets
- Issue a new IP using the console and use wireshark to see DCHP packets
- Use nslookup and use wireshark to see DNS packets
- Use wireshark to see Remote Desktop Packets

<h2>Actions and Observations</h2>

<img width="1105" height="1159" alt="image" src="https://github.com/user-attachments/assets/166e2f77-6d98-4ec8-8ced-c79be4a5fffd" />
<img width="1084" height="1071" alt="image" src="https://github.com/user-attachments/assets/91522ee8-a823-4510-9824-6362b2262d77" />
<img width="1235" height="1082" alt="image" src="https://github.com/user-attachments/assets/79cb53fe-e2c2-43ee-83ea-429ce6f2ca55" />

<p>
Create two virutal machines, one Windows Pro 10 and the other Ubuntu Linux ensure that they are in the same virutal network and resource group
</p>
<br />

<p>
<img width="1825" height="931" alt="image" src="https://github.com/user-attachments/assets/0809e081-20e2-4d66-908e-ad8bf224a295" />
</p>
<p>
Connect to the Windows Virtual Machine and then install wireshark on the virtual machine and follow the installer wizard and just keep hitting next.
</p>
<br />


<img width="939" height="724" alt="image" src="https://github.com/user-attachments/assets/d7733adc-14c0-439f-a6ce-1103d06522ce" />
<img width="1950" height="927" alt="image" src="https://github.com/user-attachments/assets/39aae994-79d1-4b24-987a-92a98428a923" />

<p>
Open up wireshark and have it filter for ICMP traffic only and then open powershell and ping the private ip address of the Linux VM. We can observe the 4 packets caught by wireshark and the 4 different messages sent through ICMP between the two machines.
</p>
<br />

<p>Creating rule</p>
<img width="1836" height="1159" alt="image" src="https://github.com/user-attachments/assets/41b46461-df01-483a-accc-f54c514323f7" />
<p>ICMP being denied</p>
<img width="985" height="578" alt="image" src="https://github.com/user-attachments/assets/e4002c4d-47f4-4ab4-8d4e-194528283da3" />
<p>ICMP being accepted after the rule was turned off</p>
<img width="979" height="340" alt="image" src="https://github.com/user-attachments/assets/77d82229-a379-41f2-baa8-bf320898354a" />

<p>
Going back to Azure access the Network Security Group and have it deny ICMP from going through by creating a new rule. Then attempt to ping again and observe how it gets blocked. Afterwards, delete the rule and ping once again to see the messages get through once again.
</p>
<br />

<p>
<img width="1966" height="922" alt="image" src="https://github.com/user-attachments/assets/ddeb6fa7-8d22-4590-a1e4-7b82ff42bb63" />
</p>
<p>
Change the filter on wireshark to observe SSH instead and then use powershell to SSH into the Linux VM from the Windows VM and observe the packets.
</p>
<br />

<p>
<img width="1955" height="925" alt="image" src="https://github.com/user-attachments/assets/d2bba283-0ed2-4527-bb80-50190a2d30c6" />
</p>
<p>
Change the filter on wireshark to instead observe DHCP and from the Windows VM powershell use the command ipconfig /renew and see the packets that get generated as the command asks for a new IP address to be used. 
</p>
<br />

<p>
<img width="1977" height="934" alt="image" src="https://github.com/user-attachments/assets/d25a46bd-9236-4dc5-949d-145eef49c1b9" />
</p>
<p>
Change the filter on wireshark to instead observe DNS packets and use nslookup on facebook.com and google.com and see the DNS packets that get generated as the VM tries to figure out the IPs associated with the domain names.
</p>
<br />

<p>
<img width="939" height="733" alt="image" src="https://github.com/user-attachments/assets/3cc6f386-d766-4322-950d-31e0b4c52d87" />
</p>
<p>
Finally change the filter to look for Remote Desktop Protocol packets(RDP) by using the filter tcp.port == 3389 which is the port RDP uses and observe how packets are constantly generated as we are actively using RDP to connect to our VM. 
</p>
<br />
