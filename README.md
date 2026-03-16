Objectives
Understand the concept of Local Area Network (LAN)
Connect multiple computers in a network
Configure IP addresses manually
Test connectivity using ping command
Enable file and printer sharing
🖥️ Hardware Requirements
2 or more Computers / Laptops
Ethernet (LAN) Cables
Network Switch or Router
Network Interface Card (NIC)
💻 Software Requirements
Windows Operating System
Network Settings (IPv4 Configuration)
Command Prompt
🌐 Network Topology
This project uses Star Topology where all computers are connected to a central switch or router.
Example:
Computer 1
     |
Computer 2 ---- Switch / Router ---- Computer 3
     |
Computer 4
⚙️ Steps to Setup LAN
Step 1: Physical Connection
Connect all computers to the switch/router using Ethernet cables.
Step 2: Configure IP Address
Go to:
Control Panel → Network and Sharing Center → Change Adapter Settings → Ethernet → Properties → IPv4
Example configuration:
Computer 1
IP Address: 192.168.1.1
Subnet Mask: 255.255.255.0
Computer 2
IP Address: 192.168.1.2
Subnet Mask: 255.255.255.0
Computer 3
IP Address: 192.168.1.3
Subnet Mask: 255.255.255.0
🔎 Testing Network Connectivity
Open Command Prompt and run:
ping 192.168.1.2
If you receive a reply, the connection is successful.
📂 File Sharing
Right-click the folder
Click Properties
Go to Sharing Tab
Click Share
Now other computers on the LAN can access the shared files.
🖨️ Printer Sharing
Go to Devices and Printers
Right-click the printer
Open Printer Properties
Enable Share this printer
✅ Conclusion
The LAN was successfully created by connecting multiple computers and configuring network settings. The systems were able to communicate with each other, and resources such as files and printers were shared across the network.
GitHub repository structure (folders + files)

bhi bana ke de sakta hoon jo teachers ko aur professional lagega. 🚀
