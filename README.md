# CompTIA-Network-Labs-OSI-Model
Hands-on CompTIA Network+ home lab series documenting my transition from theory to practical implementation. Starting with applied OSI model packet analysis and layered troubleshooting, with ongoing labs in routing, switching, and network security. All done on a VM (specifically VirtualBox, utilizing Windows 10 OS)

<h3>Part 1: Identifying the Network Components Associated with the Physical layer</h3>
---------------------------------------------------------------------------------------

First, I open "Open Network and Internet settings"
<img width="841" height="703" alt="Screenshot 2026-12-27 at 6 58 50 PM" src="https://github.com/user-attachments/assets/7e7edb8a-1fb4-420f-b452-75858d5c78d5" />

Then I click on "Change adapter options"

When "network connections" page/tab shows, I right-click on Ethernet, then go to the properties of the Ethernet
<img width="1067" height="698" alt="Screenshot 2026-12-27 at 6 31 33 PM" src="https://github.com/user-attachments/assets/ded540f7-5c86-474d-bbb1-6b11e3eeea08" />

Once I configure the Ethernet properties, I will  be in the Microsoft Hyper-V Network Adapter#3 Properties dialog box, click the Details tab

<img width="437" height="485" alt="Screenshot 2026-12-27 at 6 32 48 PM" src="https://github.com/user-attachments/assets/93b5de67-0455-45ba-92fc-d4f69e437c77" />

In the drop down menu, under property,  I will need to go to scroll down the menu to find "is connected", if the result shows "true" (Which is shown in the screenshot) it will tell us that the network adapter is connected to a network. The Physical layer of the OSI model will be used to initiate communication to other devices

<img width="437" height="485" alt="Screenshot 2026-12-27 at 6 32 48 PM" src="https://github.com/user-attachments/assets/834144f6-681b-406d-ae74-3364ea66a15a" />

<img width="411" height="485" alt="Screenshot 2026-12-27 at 6 33 50 PM" src="https://github.com/user-attachments/assets/c91ea0a4-73f3-4ca4-b30e-03f5c9a71964" />


------------------------------------------------------------------------------------------

<h3>Part2: Identifying the Data-Link Components of the OSI Model</h3>

As we may know, the Data-link layer of the OSI model consists of two components: the LLC sublayer and the MAC sublayer. Networking components that are associated with this layer are MAC addresses and network drivers. In this part, I will show/identify every component that is associated with the Data Link layer

First I click on Status while still in the ethernet setttings, then selecting change adapter options.
<img width="841" height="703" alt="Screenshot 2026-12-27 at 7 41 31 PM" src="https://github.com/user-attachments/assets/dfd723a0-ff81-4ffa-a2d5-4af617e257fc" />

Once  I get to the "driver file details" dialog box I can see the the specific software driver is displayed for the network adapter. On a physical machine, these details will differ and display the Network Interface Card’s (NIC) manufacturer's driver. The network software driver facilitates the interaction between the hardware component and the operating system and forms part of the Data-link layer of the OSI model.

<img width="712" height="701" alt="Screenshot 2026-12-27 at 7 50 48 PM" src="https://github.com/user-attachments/assets/c3901a93-15d2-4852-bc9f-423fb56153ad" />

<img width="712" height="701" alt="Screenshot 2026-12-27 at 7 51 14 PM" src="https://github.com/user-attachments/assets/63085359-8d6c-47d6-a53b-59ef86ec375f" />

Next, I open my command prompt (running it as the administrator) and use 'Ipconfig/all' By executing the command, the network configuration of the device is displayed. The device’s IP address is displayed as 172.16.0.10, and the physical address (AKA MAC Address) is also displayed. The MAC Address is associated with the specific NIC. A MAC address is a unique hexadecimal combination that is used to identify the NIC. Different hardware vendors have different combinations on how these MAC addresses are compiled.

<img width="868" height="528" alt="Screenshot 2026-12-27 at 7 58 57 PM" src="https://github.com/user-attachments/assets/4b482606-b1d3-4bf4-9b83-7b6ac681c4a2" />

After using 'Ipconfig/all' I then use the command 'arp -a' in the same command line because The Address Resolution Protocol (ARP) resolves IP addresses to MAC addresses. To facilitate network communication, an IP address needs to be assigned to the network adapter. The IP address is then allocated to the MAC address, ensuring communication to other network devices. A MAC Address functions on the Data-link layer of the OSI model.

<img width="465" height="341" alt="Screenshot 2026-12-27 at 8 08 05 PM" src="https://github.com/user-attachments/assets/0e069798-867a-4169-90b1-22f053ac80f6" />

------------------------------------------------------------------------------------------
<h3>Part3: Identifying the Components Associated with the Network Layer of the OSI Model</h3>


The network components that are associated with the Network layer of the OSI model consists of the following:

- IP address

- Subnet mask

- Default gateway

- Routing information

After looking back at the information from using 'Ipconfig/all' in the command line earlier.he output of the command, the IP address, subnet mask, and default gateway is displayed. These are core components of the Network layer.

Using the route command to create a persistent route to the different subnets enabling communication across different subnets through the router.

<img width="760" height="404" alt="Screenshot 2026-12-27 at 8 29 22 PM" src="https://github.com/user-attachments/assets/fb407302-d49a-4c93-b4b0-e46683f58008" />

Using the 'route print' command to display the routing table of the device. After configuring the network adapter with an IP address, the Network layer will facilitate the communication to the newly allocated subnet by inspecting the packets' headers to ensure they are routed to the correct destination.

<img width="760" height="646" alt="Screenshot 2026-12-27 at 8 32 00 PM" src="https://github.com/user-attachments/assets/0960bfa6-ebdb-4faa-b702-b32f75b01c6b" />

Used the 'ping 172.16.0.12' command to verify that it can communicate with another IP address on the same subnet.

<img width="536" height="327" alt="Screenshot 2026-12-27 at 8 36 18 PM" src="https://github.com/user-attachments/assets/af1ac9bf-9689-4af1-a31b-633581259441" />

------------------------------------------------------------------------------------------
<h3>Part4: Identifying Components of the Transport Layer of the OSI Model</h3>

After running the command 'netstat -ps tcp', the different TCP connections to the VM  device are displayed, including the connections' statistics. The different ports that these TCP connections use are also displayed. This information can be used for troubleshooting and determining which remote devices are connected to the local device. TCP connections are connection-oriented, which means that it includes error checking.

<img width="507" height="644" alt="Screenshot 2026-12-27 at 8 44 03 PM" src="https://github.com/user-attachments/assets/7ec09229-6f3a-45f0-b36d-8cb4a13bdc1f" />

If were to open a web browser application, like the Microsoft Edge browser, a new TCP connection would be established, as shown from the output after the command was executed. Notice that a connection to the Internet was established using the TCP protocol on port 443. The Transport layer uses the TCP protocol to establish a connection.

<img width="424" height="539" alt="Screenshot 2026-12-27 at 8 54 33 PM" src="https://github.com/user-attachments/assets/ed7f2293-6615-48d0-92c5-8ffb2cbdeab5" />

Now when we run the command 'netstat -ps udp' we will notice that there are not any current UDP connections to the local device. The DHCP service uses the UDP protocol to connect to other devices utilizing ports 67 and 68.

<img width="385" height="243" alt="Screenshot 2026-12-27 at 9 03 27 PM" src="https://github.com/user-attachments/assets/65d5f4ff-a4e5-4489-a62a-acec8bbe67d5" />

------------------------------------------------------------------------------------------
<h3>Part 5: Identifying the Components Associated with the Application Layer of the OSI Model</h3>

We can achieve this by simply opening the 'Task Manager'. The different processes running in the background that the Task Manager displays ensure that the end user can successfully launch applications 

<img width="1051" height="702" alt="Screenshot 2026-12-27 at 9 11 49 PM" src="https://github.com/user-attachments/assets/8acefd40-657d-4bb5-9af9-294dea21185d" />

---------------------------------------------------------------------------------------------------------------------------------------------
<h3>What did I learn?</h3>
From performing this home lab:
Key Takeaways & Applied Concepts:


• Physical Layer (Layer 1): Verified physical interfaces, cabling standards, and signaling components.

• Data Link Layer (Layer 2): Mapped MAC addressing, switching logic, and frame-level delivery components.

• Network Layer (Layer 3): Isolated IP logical addressing, routing components, and packet-forwarding behavior.

• Transport Layer (Layer 4): Analyzed TCP/UDP segmentation, port-level communication, and transport reliability mechanisms.

• Application Layer (Layers 5–7): Validated host-level network services and end-user application protocols.

• OSI vs. TCP/IP Architecture: Contrasted the 7-layer OSI troubleshooting model against the 4-layer TCP/IP production suite.

• Encapsulation & Decapsulation: Traced how protocol headers and trailers are added down the stack (encapsulation) and stripped upon receipt (decapsulation).
