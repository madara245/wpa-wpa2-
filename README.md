# Wireless Security Assessment: WPA/WPA2 Passphrase Strength Auditing.

This repository contains documentation and methodology for auditing wireless networks to validate passphrase strength and compliance with modern security standards. The focus is on understanding the vulnerabilities of the WPA/WPA2 4-way handshake against dictionary attacks and verifying network resilience.

> [!IMPORTANT]
> **Legal Notice:** This documentation is intended solely for authorised security audits, academic research, and network administration. Performing security assessments on networks without explicit, written permission from the owner is illegal.

---

## 📑 Theoretical Background

The core of WPA/WPA2-PSK security relies on the **4-Way Handshake**, which establishes mutually verified temporal keys without transmitting the actual Pre-Shared Key (PSK) over the air.

### The 4-Way Handshake Process

1. **ANonce (Authenticator Nonce):** The Access Point sends a random value to the client.
2. **SNonce (Supplicant Nonce):** The client generates its own random value and calculates the Pairwise Transient Key (PTK). It sends the SNonce to the AP alongside a Message Integrity Code (MIC).
3. **GTK Distribution:** The AP verifies the MIC, derives the PTK, and sends the Group Temporal Key (GTK) to the client.
4. **Confirmation:** The client confirms that the keys are installed.

### The Vulnerability

Because the initial exchange includes the nonces and the resulting MIC, an observer capturing these packets can attempt an **offline dictionary attack**. The auditor uses computational resources to mathematically derive potential keys from a wordlist, hashing them with the network SSID to see if they generate a matching MIC. If a match is found, the passphrase is high-entropy deficient.

---

## 🛠️ Assessment Framework

In a standard compliance audit, administrators evaluate the wireless environment using the following conceptual phases:

### 1. Environment Monitor Mode

Before analysis can occur, the wireless interface must be placed into a state that allows it to capture ambient 802.11 frames rather than just traffic directed to the host.

* **Objective:** Identify the target BSSID (MAC address) and operational channel.

### 2. Handshake Capture

The audit requires capturing the authentication frames of a legitimate device connecting to the network.

* **Mechanism:** Passive observation of a natural reconnection, or active frame generation (such as sending deauthentication frames) to prompt a target device to re-authenticate and broadcast the handshake.

### 3. Cryptographic Verification

Once the `.cap` or `.pcap` file containing the 4-way handshake is acquired, verification tools (such as `aircrack-ng`) attempt to validate the password robustness against standard administrative policy lists.

---

## 🛡️ Defensive Remediation & Mitigation

To secure wireless networks against handshake interception and offline brute-force attempts, implement the following controls:

* **Upgrade to WPA3:** WPA3 replaces the Pre-Shared Key exchange with **Simultaneous Authentication of Equals (SAE)**. SAE utilizes a zero-knowledge proof mechanism that is immune to offline dictionary attacks, even if the initial handshake exchange is captured.
* **Enforce Complex Passphrases:** If WPA2 must be maintained due to legacy hardware constraints, ensure the PSK is random, high-entropy, and at least 16+ characters long to render dictionary attacks computationally unfeasible.
* **Utilize 802.1X (WPA-Enterprise):** Transition from a shared password (PSK) to individualized authentication via a RADIUS server, ensuring unique credentials per user or device.
* **Disable WPS (Wi-Fi Protected Setup):** WPS PIN methods are highly susceptible to fast online brute-force attacks and should be disabled entirely on production access points.
