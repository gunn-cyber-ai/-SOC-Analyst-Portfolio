# Project 1: Windows Security Log & Brute-Force Analysis

## Objective
Simulated multiple failed login attempts on a Windows endpoint to analyze host-based authentication logs and distinguish between benign user errors and brute-force attacks.

## Tools Used
* Windows Event Viewer
* Windows Security Logs (Event IDs 4625 & 4624)

## Investigation Steps
1. Simulated 3 failed login attempts followed by 1 successful login.
2. Filtered Windows Security Logs for **Event ID 4625** (Failed Logon) and **Event ID 4624** (Successful Logon).
3. Analyzed **Logon Type 2** (Interactive/Local keyboard) and failure reasons to confirm the activity was a local password mistype rather than a remote RDP brute-force attack.

## Key Takeaway
Monitoring spikes in Event ID 4625 followed by Event ID 4624—especially for **Logon Type 10 (RDP)** or **Logon Type 3 (Network)**—is critical for detecting credential stuffing and brute-force compromises.
