# 🖧 Two-Department Network Design

**A Cisco Packet Tracer mini-project: one network address, two departments, full connectivity**

## 📌 Task

Connect the **ACCOUNTS** and **DELIVERY** departments using `192.168.40.0/24`, so that PCs in DELIVERY can ping PCs in ACCOUNTS.

## 🛠️ Components

- 1 Cisco 2911 router
- 2 Cisco 2960 switches
- 4 PCs and 2 printers
- Copper straight-through cables

## 🗺️ Topology

<img width="785" height="387" alt="Screenshot 2026-12-31 120741" src="https://github.com/user-attachments/assets/179bc921-8ede-4715-a764-3117506f0011" />


## ✂️ Subnetting

Borrowing 1 host bit turns `/24` into two `/25` networks (mask `255.255.255.128`), each with 126 usable addresses.

| Department | Network | Usable range | Broadcast | Gateway |
|---|---|---|---|---|
| ACCOUNTS | 192.168.40.0 | .1 to .126 | .127 | 192.168.40.1 |
| DELIVERY | 192.168.40.128 | .129 to .254 | .255 | 192.168.40.129 |

## 🔢 IP Addressing

| Device | IP address | Department |
|---|---|---|
| PC1 | 192.168.40.2 | ACCOUNTS |
| PC0 | 192.168.40.3 | ACCOUNTS |
| Printer0 | 192.168.40.4 | ACCOUNTS |
| PC2 | 192.168.40.130 | DELIVERY |
| PC3 | 192.168.40.131 | DELIVERY |
| Printer1 | 192.168.40.132 | DELIVERY |

## ⚙️ Router Configuration

    enable
    configure terminal
    interface g0/0
     ip address 192.168.40.1 255.255.255.128
     no shutdown
     exit
    interface g0/1
     ip address 192.168.40.129 255.255.255.128
     no shutdown
     end
    write memory

No static routes or routing protocol are needed, because both subnets are directly connected to the router.

## ✅ Result

PC2 (DELIVERY) pinged both PCs in ACCOUNTS with **0% packet loss**. `TTL=127` shows that the replies crossed one router.

<img width="943" height="526" alt="Screenshot 2026-12-31 120906" src="https://github.com/user-attachments/assets/323f4c9a-1b2c-4cc4-8b1a-76b619ac9337" />


## 🎯 What I Learned

- Subnetting a `/24` network
- Configuring router interfaces as default gateways
- How ARP, ICMP and TTL work across a router

## 🔮 Future Scope

To add a third department, re-plan with `/26` subnets. This gives four subnets of 62 usable hosts each, leaving one spare. The router would also need a third interface or VLANs with router-on-a-stick.

## 👩‍💻 Author

**Dhanushree N A**
[GitHub](https://github.com/dhanushree4406) | [LinkedIn](https://linkedin.com/in/dhanushree2002)
