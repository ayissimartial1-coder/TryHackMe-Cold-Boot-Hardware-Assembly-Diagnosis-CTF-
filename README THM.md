# 🛠️ TryHackMe: Cold Boot — Walkthrough & Room Write-Up

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Hardware%20%2F%20DFIR-blue)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

An interactive hardware diagnosis and system assembly walkthrough based on the TryHackMe room **Cold Boot**.

---

## 📌 Scenario Overview

In this scenario, an endpoint workstation was delivered in a completely dismantled/malfunctioning state. As a Junior Analyst, you are assigned to inspect the physical hardware, consult an operational technical notebook detailing each component, correctly assemble/fix every internal part into its designated slot, and submit the restored machine to the **Senior SOC Analyst**.

---

## 🎯 Objectives

- [x] Review the on-site **Technical Notebook** for component specifications and motherboard layout instructions.
- [x] Identify and audit each internal hardware component.
- [x] Correctly seat and install all physical components into their proper sockets/connectors.
- [x] Verify system boot functionality and retrieve the final completion flag.
- [x] Report findings and hardware status to the Senior SOC Analyst.

---

## 🧰 Hardware & Components Checklist

| Component | Description / Function | Target Slot / Interface | Status |
| :--- | :--- | :--- | :---: |
| **CPU (Processor)** | Central Processing Unit | CPU Socket (ZIF / LGA) | Custom Check |
| **CPU Cooler / Heatsink** | Thermal dissipation unit | Over CPU Socket | Custom Check |
| **RAM (Memory Module)** | System volatile memory | DIMM Slots (Dual-Channel) | Custom Check |
| **Storage Drive (HDD/SSD)** | Non-volatile primary storage | SATA Header / M.2 Slot | Custom Check |
| **GPU (Graphics Card)** | Dedicated video renderer | PCIe x16 Slot | Custom Check |
| **Power Supply Unit (PSU)** | AC-to-DC power distribution unit | Case PSU Bay / ATX Power Connectors | Custom Check |

---

## 📝 Step-by-Step Walkthrough

### 1. Consulting the Technical Notebook
Before handling any physical components, open and review the provided in-lab **Technical Notebook**:
- Cross-reference the serial numbers and component specifications against the target motherboard layout.
- Note the required installation order (e.g., installing the CPU and RAM before mounting larger cooling units or GPUs).

### 2. Physical Inspection & Alignment
- **CPU & Cooling:** Align pin 1 / golden triangle marker on the CPU with the socket on the motherboard. Secure the retention arm and mount the cooling unit.
- **RAM Installation:** Verify DIMM slot alignment notches. Press firmly until locking tabs snap into place.
- **Expansion Cards (GPU):** Insert into the primary PCIe x16 slot until the retaining latch locks.
- **Storage & Power Cables:** Secure the storage drive in its bay, attach data cables (SATA/NVMe), and route main 24-pin ATX and 8-pin CPU power connections.

### 3. System Boot & Flag Extraction
Once all components are fitted in their correct locations, initiate the system power sequence:
- System passes POST (Power-On Self-Test).
- Retrieve the final validation flag to hand off to the Senior Analyst.

```text
Final Flag: THM{cold_boot_compl3t3}
```

---

## 📑 Escalation Report (Senior SOC Analyst Submission)

```text
======================================================================
INCIDENT / REPAIR REPORT
======================================================================
TO:        Senior SOC Analyst
FROM:      Junior Analyst
DATE:      2026-07-31
SUBJECT:   Workstation Hardware Restoration - Case: Cold Boot

SUMMARY:
The assigned workstation was physically audited and completely reassembled 
following the hardware specification manual. All internal components (CPU, 
RAM, GPU, Storage, PSU) have been verified, aligned, and securely seated in 
their respective slots.

SYSTEM STATUS: Operational / POST Passed
FLAG CAPTURED: THM{cold_boot_compl3t3}

RECOMMENDATIONS:
1. Ensure physical chassis locks are engaged to prevent tampering with internal slots.
2. Maintain updated hardware inventory logs for quick reference during incident response.
======================================================================
```

---

## 💡 Key Lessons Learned

- **Hardware Fundamentals Matter:** Understanding motherboard layouts, socket types, and pin alignments is essential for both physical security and incident response.
- **Follow Documentation:** Referencing component manuals/notebooks ensures parts are seated correctly without causing physical damage to sensitive interfaces.
