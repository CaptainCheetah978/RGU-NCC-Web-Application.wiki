# Welcome to the NCC RGU Cadet Management System Wiki! 

**Jai Hind!**

This Wiki is your comprehensive guide to the Cadet Management System.

This system was built to modernize battalion administration-transitioning manual administrative tasks into a secure and offline-capable digital platform. Let's get started.

## What's inside?

We have structured the documentation into three core manuals:

1. **[User Guide](User-Guide.md)**: The complete field manual for all ranks. From first-time logins and offline attendance marking, to thoughtfully archiving graduating cadets to the Alumni vault. If you need to know how a feature works, start here.
2. **[Developer Guide](Developer-Guide.md)**: The engineering blueprint. Read this to understand our offline synchronization queue, our database architecture, and how we achieve perfectly smooth scrolling with thousands of active cadets.
3. **[Troubleshooting and FAQ](Troubleshooting-and-FAQ.md)**: The diagnostic center. Before opening an issue, check here. If you encounter quirks with mobile ID card printing, or if you need to manually resolve a synchronization conflict, we've documented the solutions.

---

## Interactive Feature Gallery

Explore the core specialized modules that power the NCC RGU platform:

| Feature | Description | Target User |
| :--- | :--- | :--- |
| **PWA Launcher** | Install the system as a mobile app for full-screen, reliable access. | All Ranks |
| **Offline Sync** | Mark attendance without 4G/5G; data queues locally and auto-syncs. | SUO / UO |
| **DOM Virtualization** | Scroll through 2,000+ cadet records without browser lag or crashes. | Admin |
| **Dynamic ID Security** | Generate Digital ID cards with anti-replay JWT QR codes and visual live-ness layers. | Cadet |
| **Private Notes** | Secure, auditable messaging with read receipts and ANO escalation. | All Ranks |
| **Alumni Archive** | Cleanly transition graduated cadets out of active rolls without losing data. | ANO / SUO |

---

## System Overview

A quick visual tour of the platform's core capabilities.

### The Secure Gateway
*(Your encrypted entry point. Ensure your PIN is kept confidential.)*  
<br>
![Login Screen](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/login.png)

### The Command Dashboard
*(Real-time intelligence. Monitor your unit's attendance rate and activity log dynamically.)*  
<br>
![Dashboard Overview](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/dashboard.png)

### The Cadet Registry
*(Virtualization ensures this list scrolls smoothly, no matter how large the battalion grows.)*  
<br>
![Cadet Registry](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/registry.png)

### Offline-Tolerant Attendance
*(Built for the parade ground. Mark attendance offline, and the system will automatically sync to the server when you return to internet coverage.)*  
<br>
![Attendance Tracking](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/attendance.png)

### Profile Vault
*(Your digital record, complete with certificate uploads and historical performance.)*  
<br>
![Cadet Profile](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/profile.png)

### Digital Identity (Dynamic QR Verification)
*(Scan the rotating JWT. Verify it cryptographically. Print a physical fallback copy.)*  
<br>
![Digital ID Card](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/id-card.png)

### Secure Comms (Private Notes)
*(Direct, auditable communication between Cadets, SUOs, and the ANO, complete with read receipts.)*  
<br>
![Messaging Interface](https://raw.githubusercontent.com/CaptainCheetah978/RGU-NCC-Web-Application/main/public/screenshots/messages.png)

---

## Contributing

If you have discovered a bug, or if you want to help expand the application, please refer over to our [Contribution Guidelines](https://github.com/CaptainCheetah978/RGU-NCC-Web-Application/blob/main/CONTRIBUTING.md) on the main repository.
