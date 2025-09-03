# Stratix 5700 + ETAP VLAN Pass‑Through Lab

Prove that 802.1Q VLAN tags traverse Allen‑Bradley 1783‑ETAP modules transparently by trunking between two ports on a Cisco Stratix 5700 with ETAPs inline.

> **Goal:** Show end‑to‑end connectivity per VLAN across the ETAP path, capture VLAN tags in Wireshark, and verify no errors on the trunk interfaces.

---

## 1) Topology

```
                +----------------------+
 Laptop (NIC1)  |                      |   Fa1/1 (trunk) ----> [ETAP #1 Device]
   VLAN 10 ---- Fa1/3 [Stratix 5700]    
                |                      |   Fa1/2 (trunk) <---- [ETAP #2 Device]
 Laptop (NIC2)  |                      |
 VLAN 10/20/30- Fa1/4 [Stratix 5700]   
                +----------------------+

 [ETAP #1 Link1] ----(copper)---- [ETAP #2 Link1]
 [ETAP #1 Link2] ----(fiber )---- [ETAP #2 Link2]

```
**NIC roles**

* **NIC1 ->** fixed in vlan 10 for mgmt + baseline testing
* **NIC2 ->** swapped between vlan 10,20, and 30 for cross-VLAN tests

  
**ETAP port roles**

* **Link1 / Link2:** ring/line interconnect between ETAPs
* **Device:** plug the Stratix trunk port here (one device port per ETAP)

---

## 2) Hardware & Software

* Cisco **Stratix 5700** (IOS‑based) 10/100/1000, SSH/console access
* Two **Rockwell 1783‑ETAP** modules (3‑port ENet/IP tap)
* one test host (laptop using 2 NICs)
* Copper & fiber patch leads (as required by Link1/Link2)

---

## 3) Addressing & VLAN Plan

| VLAN | Name           | SVI (switch mgmt) | Laptop NIC1     | Laptop NIC2    |
| ---: | -------------- | ----------------- | --------------- | --------------- |
|   10 | ETAP\_TEST\_10 | `10.2.10.5/24`    | `10.2.10.10/24` | `10.2.10.20/24` |
|   20 | ETAP\_TEST\_20 | `10.2.20.5/24`    | (unused) | `10.2.20.20/24` |
|   30 | ETAP\_TEST\_30 | `10.2.30.5/24`    | (unused) | `10.2.30.20/24` |

> Only one default gateway should be set on the laptop at a time (the active VLAN’s SVI)

---

## 4) Port Map (Stratix)

| Port  | Mode   | VLAN(s)       | Purpose                          |
| ----- | ------ | ------------- | -------------------------------- |
| Fa1/1 | trunk  | 10,20,30      | To **ETAP #1 Device**            |
| Fa1/2 | trunk  | 10,20,30      | From **ETAP #2 Device**          |
| Fa1/3 | access | 10            | **Laptop NIC 1**                     |
| Fa1/4 | access | 10/20/30 | **Laptop NIC 2**                |


---

## 5) Configuration (Stratix 5700)

> Adjust interface numbers if your chassis differs. Some Stratix platforms don’t require `encapsulation dot1q`; omit if rejected.

```bash
! Create VLANs
conf t
 vlan 10
  name TEST_VLAN10
 vlan 20
  name TEST_VLAN20
 vlan 30
  name TEST_VLAN30
 exit
!
! SVI for mgmt/testing
 interface vlan 10
  ip address 10.2.10.5 255.255.255.0
  no shutdown
 exit
 interface vlan 20
  ip address 10.2.20.5 255.255.255.0
  no shutdown
 exit
 interface vlan 30
  ip address 10.2.30.5 255.255.255.0
  no shutdown
 exit
!
! Trunks (not strictly required in single-switch lab, but left for future growth)
 interface fa1/1
  switchport mode trunk
  switchport trunk allowed vlan 10,20,30
 exit
 interface fa1/2
  switchport mode trunk
  switchport trunk allowed vlan 10,20,30
 exit
!
! Access ports for hosts
 interface fa1/3
  switchport mode access
  switchport access vlan 10
  spanning-tree portfast
  no shutdown
 exit
 interface fa1/4
  switchport mode access
  switchport access vlan 10
  spanning-tree portfast
  no shutdown
 exit
end
write memory

```

**Bringup prerequisites for SVI up/up**

* At least **one** port in VLAN 10 must be **link‑up** (Fa1/3 or a trunk carrying 10).

---

## 6) Cabling Instructions

1. **Stratix Fa1/1** → **ETAP #1 Device**
2. **ETAP #1 Link1** → **ETAP #2 Link1** (copper)
3. **ETAP #1 Link2** → **ETAP #2 Link2** (fiber)
4. **ETAP #2 Device** → **Stratix Fa1/2**
5. **Laptop NIC1** → **Fa1/3** (fixed to access VLAN 10)
6. **Laptop NIC2** → **Fa1/4** (access VLAN 10, or change to 20/30 for multi‑VLAN tests)
7. **Wireshark laptop** → **Fa1/5** if using SPAN

> ETAP Device ports are for attaching the Stratix; Link1/Link2 interconnect ETAPs.

---

## 7) Verification Checklist

### 7.1 Switch state

```bash
show vlan brief
show interfaces trunk
show ip interface brief | include Vlan10
```

**Expected:**

* VLANs 10/20/30 present
* <img width="640" height="340" alt="image" src="https://github.com/user-attachments/assets/0c106bac-a4a9-49e1-b465-a6ab7455af80" />

* Fa1/1 & Fa1/2 listed as trunks, allowing 10/20/30
* <img width="578" height="273" alt="image" src="https://github.com/user-attachments/assets/5ed80055-26cc-48c2-a83a-3b523b205632" />

* `Vlan10` is **up/up** with `10.2.10.5`
<img width="600" height="49" alt="image" src="https://github.com/user-attachments/assets/c1130035-d75f-4ddc-960f-94c72f4c44c4" />


### 7.2 Host addressing

* **NIC1 (Fa1/3):** `10.2.10.10/24`, GW `10.2.10.5` (optional)
* **NIC2 (Fa1/4):** `10.2.10.20/24` *(or 20/30 subnets for multi‑VLAN)*

### 7.3 Basic pings

From **Laptop**:

```CMD prompt
ping 10.2.10.5    # Switch SVI (VLAN 10)
ping 10.2.10.20   # NIC2 (same VLAN test)
```
<img width="407" height="87" alt="image" src="https://github.com/user-attachments/assets/2b330ad1-772b-441a-8724-9f5455f47372" />
<img width="408" height="89" alt="image" src="https://github.com/user-attachments/assets/505a97bf-a0f3-4090-a4a4-e17b1fbdd04c" />

From **switch**:

```bash
ping 10.2.10.10
ping 10.2.10.20
show arp | include 10.2.10
```
Note that I don't have example screenshots for this step because my organization prevents me from altering windows firewall rules to allow responses to ICMP requests from the switch. 

### 7.4 Prove pass‑through via ETAP

* Ensure traffic between Fa1/3 and Fa1/4 **must traverse** Fa1/1 → ETAPs → Fa1/2 (e.g., if they’re on different physical segments bridged only by that path). Observe counters:

```bash
show interfaces fa1/1 counters
show interfaces fa1/2 counters
```
**Before running ping tests from laptop**

<img width="563" height="201" alt="image" src="https://github.com/user-attachments/assets/be711913-54ec-4068-8d45-b0f7a2b766f1" />

**Expected:** counters increment during pings; errors remain 0.

**After running ping tests from laptop**

<img width="555" height="200" alt="image" src="https://github.com/user-attachments/assets/2507037b-cc6e-40d1-b944-5230457918f9" />

```outUcastPkts = 23``` for both Fa1/1 and Fa1/2 after ping testing means that the switch forwarded ping frames **out** toward ETAP1, and those same frames arrived back from the ETAP path on Fa1/2

#### Both trunk ports showed equal increases in unicast in/out with zero errors during ping tests → the frames left the switch with a VLAN tag, passed the ETAPs, returned on the other trunk, and got back to the host unharmed.
---

## 8) Multi‑VLAN Tests (Optional)

1. Change **Fa1/4** to VLAN 20 or VLAN 30 as needed:

```bash
conf t
 interface fa1/4
  switchport access vlan 20   ! or 30
 end
```

2. Readdress **NIC2** accordingly (`10.2.20.20/24` or `10.2.30.20/24`).
3. Ping test from NIC2 to its VLAN SVI
   ```bash
   ping 10.2.20.5  :: if Fa1/4 is in VLAN 20
   ping 10.2.30.5  :: if Fa1/4 is in vlan 30
   ```
   Successful replies show that NIC is in the right vlan and the switch is correctly handling the traffic being sent.

4. Do the same test using the trunk counters on Fa1/1 and Fa1/2
   
---

## Useful Show Commands

```bash
show vlan brief
show interfaces trunk
show interface fa1/1 status
show interface fa1/1 switchport
show interfaces fa1/1 counters
show ip interface brief
show arp | include 10.
show running-config | section interface Vlan
show running-config interface fa1/1
show monitor session 1
```

---
