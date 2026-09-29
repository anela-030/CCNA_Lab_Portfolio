# Lab 01: Switch Baselines & Port Security

## Overview
This lab establishes an enterprise security baseline on a Cisco Catalyst 2960 switch using Cisco Packet Tracer. It demonstrates Layer 2 access control via Port Security (sticky MAC learning, violation handling) and hardens device management access.

---

## Topology & Addressing
* **Switch (S1):** Cisco Catalyst 2960
* **Host PC 0 (Authorized):** `192.168.1.10 /24`
* **Host PC 1 (Target):** `192.168.1.20 /24`
* **Rogue Host (Laptop):** `192.168.1.50 /24`

---

## Technical Implementations

### 1. Management Plane Hardening
* Set local device hostname (`S1`).
* Configured legal notification banner (`banner motd`).
* Set privileged EXEC access secret using secure hashing (`enable secret class`).
* Secured console (`line con 0`) and remote terminal lines (`line vty 0 15`) with timeouts (`exec-timeout 10 0`) and `logging synchronous`.
* Encrypted all cleartext passwords in the configuration file using `service password-encryption`.

### 2. Attack Surface Reduction
* Administratively disabled all unused FastEthernet interfaces (`Fa0/2 - 24`) and unused Gigabit interface (`Gi0/2`) to prevent unauthorized physical connections:
  ```text
  interface range FastEthernet0/2 - 24
  shutdown
  description UNUSED_PORT_PARKED
  exit
  interface GigabitEthernet0/2
  shutdown
  description UNUSED_GIG_PARKED
  exit

interface FastEthernet0/1
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky

interface FastEthernet0/1
shutdown
no shutdown

interface FastEthernet0/1
switchport port-security violation restrict

S1# show port-security interface FastEthernet0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Security Violation Count   : 2


3. **IOS CLI Output Formatting in Packet Tracer Simulation:**
   * **Issue:** Attempting to disable output paging using `terminal length 0` failed with an `% Invalid input detected at '^' marker` error.
   * **Root Cause:** Cisco Packet Tracer implements a lightweight subset of Cisco IOS features and does not fully emulate user EXEC terminal configuration parameters on standard Catalyst 2960 models.
   * **Resolution:** Used standard paginated command execution (`show running-config`), advancing through configuration pages using the spacebar to extract the full running configuration for documentation backup.

## Troubleshooting & Verification Observations

1. **Spanning Tree Protocol (STP) Forwarding Delay:**
   * **Issue:** When the unauthorized laptop was initially connected, sending ping traffic failed to trigger the security violation counter (counter remained at `0`).
   * **Root Cause:** The interface was in the STP *Listening/Learning* phase (amber link status). Frames were being dropped at the Layer 2 Spanning Tree boundary before reaching the port security engine.
   * **Resolution:** Allowed STP convergence to complete until the interface entered the *Forwarding* state (green link) prior to generating traffic.

2. **Sticky MAC Retention Across Topology Adjustments:**
   * **Issue:** Replacing or recreating the host device generated an unexpected MAC mismatch, preventing the switch from recognizing the test device properly.
   * **Root Cause:** Sticky MAC entries persist in the active running configuration and secure MAC table unless administratively cleared.
   * **Resolution:** Inspected the secure table with `show port-security address` and properly re-associated the interface's sticky binding to match the active host identity.

### 4. Save as `README.md`
1. In TextEdit, press **`Cmd + S`** (or click **File** $\rightarrow$ **Save...**).
2. In the **Save As:** field, type:
   `README.md`
3. Navigate to your lab folder:
   **Cisco** $\rightarrow$ **CCNA_Lab_Portfolio** $\rightarrow$ **Phase-01_Switching_and_Edge_Security** $\rightarrow$ **Lab-01_Switch_Baselines_and_Port_Security** [source: 2, 3]
4. Make sure the dropdown at the bottom says **Plain Text Encoding: Unicode (UTF-8)**.
5. If an option appears saying *"If no extension is provided, use .txt"*, uncheck it, or make sure the file name is strictly `README.md`.
6. Click **Save**.
   *(If macOS asks: *"Are you sure you want to use the extension .md instead of .txt?"*, choose **Use .md**).*

---

Once saved, open that folder in Finder—you should see your `.pkt` file, `S1-running-config.txt`, and `README.md` all sitting together cleanly!

