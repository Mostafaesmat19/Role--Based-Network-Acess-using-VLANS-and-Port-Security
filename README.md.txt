# Role-Based Network Access Using VLANs and Port Security

#  Project Overview
This project demonstrates the implementation of a **Role-Based Network Access** model in an enterprise environment using *VLANs* and *Port Security* in Cisco Packet Tracer.

The network is designed to separate users based on their departments (roles) while maintaining secure and efficient communication within the same physical infrastructure.
---
# 🏢 Departments & VLAN Assignment
Each department is assigned a dedicated VLAN to ensure network segmentation and access control.

 Department : VLAN ID
 IT : VLAN 2 
 Accounts : VLAN 3 
 Sales : VLAN 4 
 HR : VLAN 5 
 Security : VLAN 6 
---

#  Why VLANs Were Used
Although all devices are connected to the same physical switches, *VLANs were implemented to logically separate the network*.

Using VLANs allows:
- Isolation between departments
- Reduced broadcast traffic
- Improved network security
- Role-based access control

Devices in different VLANs **cannot communicate with each other** unless explicitly allowed.

---

#  Inter-Switch Communication
- Multiple switches are used across different floors
- Switches are interconnected using *Trunk Links*
- Trunk ports allow multiple VLANs to pass through a single physical link

This design enables scalability and centralized VLAN management.
---

# 🔐 Port Security Implementation
Port Security is configured on access ports to restrict unauthorized device access.

Key features:
- Each port is bound to a specific MAC address
- Unauthorized devices trigger security actions
- Prevents MAC address spoofing and unauthorized access

---

#  Technologies & Concepts Used
- Cisco Packet Tracer
- VLAN Configuration
- Access & Trunk Ports
- Port Security
- Enterprise LAN Design
- Role-Based Network Access Control

---

# ✅ Key Outcomes
- Logical separation of departments using VLANs
- Secure access control using Port Security
- Scalable enterprise-ready network design
- Realistic simulation of a corporate LAN environment

---
##  How to Test the Network
1. Open the project in **Cisco Packet Tracer**
2. Load:
3. Test connectivity between devices in the same VLAN
4. Verify isolation between different VLANs
5. Attempt unauthorized device access to test Port Security

---

## 👤 Author
*[Mostafa Esmat Abdelmooty]*

---

# 📄 License
This project is created for learning purpose.


