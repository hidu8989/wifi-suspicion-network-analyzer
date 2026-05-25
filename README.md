# wifi-suspicion-network-analyzer
# Wi-Fi Suspicion Network Analyzer

An analytical blueprint and user interface prototype designed for an advanced Android application that maps local wireless environments, audits network security postures, and flags rogue or suspicious access points. This system focuses on identifying severe wireless vulnerabilities—such as Evil Twin attacks, rogue packet sniffing, and insecure configurations—before a user connects.

---
## 📊 Project Status: 📐 Conceptual Architecture & Ongoing Development
> **Note:** This repository currently holds the complete structural logic, step-by-step heuristic scanning flows, and system architecture blueprints for the application. The Android (Kotlin/Java) hardware integration scripts for broadcast packet capturing are actively under development in a local testing environment and will be pushed upon validation.
---

## 🎯 Why I Built This (The Mission)

With the massive expansion of public Wi-Fi networks in cafes, restaurants, hotels, and shared working spaces, wireless security has become a major blind spot. Most everyday smartphone users connect to any network labeled "Free Wi-Fi" without realizing they could be walking directly into a network packet-sniffing trap. 

Hackers frequently set up cheap hardware tools to broadcast fake networks (Evil Twin attacks) designed to intercept private passwords, banking details, and personal data logs. I designed this application framework to act as an automated, proactive defense line. Instead of blindly trusting a connection, this tool breaks down wireless telemetry data into clear, actionable safety ratings to protect users from malicious network interception.

---

## 🛠️ Main Features
- **Access Point Mapping:** Scans and indexes local Wi-Fi networks, displaying technical metrics like BSSID, RSSI (signal strength), and frequency channels.
- **Suspicion Scoring Engine:** Analyzes network attributes to calculate a live security risk factor for each nearby access point.
- **Rogue AP Detection:** Flags sudden changes in network configurations or duplicate SSIDs that mimic legitimate home or corporate networks (Evil Twin tracking).
- **Encryption Auditing:** Automatically isolates and warns users about unencrypted open Wi-Fi networks or weak security protocols (WEP/WPA basic).

---

## ⚙️ Detailed System Architecture & How It Works

This application framework is split into two logical layers: the Front-End User Interface and the Backend Scanning Engine.

### 1. Front-End User Experience (UI) Layout
The user interface is structured around a real-time diagnostic dashboard:
- **The Main Telemetry Panel:** Displays an interactive list of active local networks sorted by signal strength and safety ratings.
- **Visual Alert Banners:** Dynamically toggles interface color schemes (Green for verified/secure, Yellow for unencrypted open networks, and Red for highly suspicious rogue access points).
- **Log Inspector:** A dedicated terminal view inside the application that outputs continuous network status notifications and packet structure summaries.

### 2. Backend Operations & Scanning Logic
The core application flow uses a step-by-step heuristic approach to judge network safety:

#### Phase A: Network Discovery (Wi-Fi Scanning)
The application utilizes the device's wireless hardware components to execute broadcast scans. It captures wireless data packages containing beacon frames from all surrounding routers, pulling essential metadata:
- **SSID & BSSID:** The broadcast name and the hardcoded MAC address of the physical router.
- **Capabilities String:** Tells the app whether the router uses secure configurations or vulnerable, outdated setups.

#### Phase B: Heuristic Cross-Referencing
Once metadata is collected, it goes through the suspicion calculation logic:
- **The Identity Check:** If the app sees two routers broadcasting the exact same name (`SSID`) but they have completely different hardware addresses (`BSSID`), the system immediately flags this anomaly as a potential **Man-in-the-Middle / Evil Twin attack**.
- **Signal Paradox Engine:** If an open public network suddenly shows an incredibly high signal strength overriding known local home configurations, the app marks it for protocol investigation.

#### Phase C: Operational Flow
