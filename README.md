# Nekosia

> **Nekosia:** An end-to-end simulated national platform combining private network infrastructure, interactive transit maps, and public digital services.

---

## 📖 About This Project
**Nekosia** is a fictional country originally created as part of the worldbuilding for my chat-style novel on ReadAwrite: *"คุณนายอกหัก กับคุณหญิงขี้ซึน (Heartbroken Boy & Tsundere Lady)"*. The story draws partially from my own life experiences, and I created Nekosia to add depth, culture, and realism to the narrative.

---

## 💡 Motivation: Why I Built Nekosia
To be honest, I have always dreamed of designing an ideal version of a country where people live happily with a healthy economy — for instance, where **1–3 Wine** (Nekosia's currency, roughly **$0.70–$2.09 USD**) is enough to buy a full meal box.

I previously brought Nekosia's lore into my Minecraft server (currently offline due to internal issues). One day, I asked myself: *"What if I could make Nekosia feel even more real — by giving it its own actual country-code Top-Level Domain (`.ns`) and private national internet?"* That question sparked this entire engineering project.

---

## 🛠️ How It Became Real
I started by researching whether a custom ccTLD could be built independently, using AI as a research assistant to accelerate my learning. I discovered it was possible by combining a **VPN, Private DNS, and Web Server**.

From there, I set up and configured the infrastructure from scratch:
* **OS & Virtualization:** Deployed an **Ubuntu Server** virtual machine.
* **Private DNS:** Installed **AdGuard Home** to resolve the custom `.ns` ccTLD inside the network.
* **Web & Routing Engine:** Configured **Caddy** to serve websites and dynamically route subdomains.
* **Secure Access:** Set up **WireGuard** to build **Nekosia VPN**, allowing encrypted access from anywhere.

### 📌 Current Status *(Updated: 22 Dec 2026)*
* The custom `.ns` intranet infrastructure is up and running — accessible directly from my **PC** , **mobile phone** and **iPhone Simulator**.

---

## 🏗️ Project Structure & Architecture

All project site files are organized inside `~/sites`:

### 1. Directory & Dynamic Subdomain Convention
```text
~/sites/
├── yoursites.ns/                 --> http://yoursites.ns
│   ├── index.html
│   ├── about/                    --> http://yoursites.ns/about/ (Sub-directory)
│   └── sub_X952SUBDOMAIN/        --> http://sub.yoursites.ns (Auto Subdomain)
└── yoursites.xx.ns/              --> http://yoursites.xx.ns
```
* Simply create a folder named after any `.ns` domain inside `~/sites/` and Caddy serves it automatically.
* Add `_X952SUBDOMAIN` to the end of a nested folder name, and Caddy automatically resolves it as a **subdomain** (while blocking direct path access to `_X952SUBDOMAIN` from the parent domain).
* Regular folders inside a domain folder behave as standard URL paths/sub-directories.

### 2. Network & Request Flow
```mermaid
flowchart LR
    A["Client Device (PC / Mobile)"] <-->|"Nekosia VPN (WireGuard via nekosia.ikkiwp09.com)"| B["Ubuntu Server VM"]
    B <-->|"DNS Resolution (*.ns)"| C["AdGuard Home DNS"]
    B <-->|"HTTP / Reverse Proxy"| D["Caddy Web Server"]
    D --> E["Static Sites & Web Apps"]
```

---

## 📸 Project Preview

<div align="center">

| Light Mode (Physical Device) | Dark Mode (iPhone Simulator) |
| :---: | :---: |
| <img width="280" alt="iPhone XR - iOS 18.7.11" src="https://github.com/user-attachments/assets/ce5d4be9-e3e4-4114-85c5-2ba3641dc4f7"/> | <img width="280" alt="iPhone 17 Pro Max - iOS 26.5" src="https://github.com/user-attachments/assets/0576ca44-2944-486e-98be-a395f6d8264c"/> |
| **iPhone XR** (Physical Device)<br><sub>iOS 18.7.11</sub> | **iPhone 17 Pro Max** (iPhone Simulator)<br><sub>iOS 26.5</sub> |

<br>

<p>
  <img width="620" alt="iMac 2020 running via reims-cli on CachyOS" src="https://github.com/user-attachments/assets/d3cf7984-7375-4614-814a-118f0cd80173"/>

  <br>
  <strong>iMac 2020</strong><br>
  <sub>macOS 26.7.4 — Running iPhone Simulator via <code>reims-cli</code> on CachyOS</sub>
</p>

<p>
  <em>Sample of the <strong>Train Timetable System</strong> (<code>timetable.railway.go.ns</code>), displaying route <strong>CNE21</strong> from <strong>Nashya Central Station (Neko City)</strong> to <strong>Nuer Mek Station (Netraneko)</strong>.</em>
</p>

</div>

---

## 🎓 Note for Reviewers
This project is part of my **university admission portfolio**, representing both my creative worldbuilding passion and my hands-on journey into Linux administration, networking, and system architecture. Thank you sincerely for taking the time to explore Nekosia and read through my project!

---

## 🔗 Links & Contact
* **Homepage:** [nekosia.ikkiwp09.com](https://nekosia.ikkiwp09.com)
* **Join Nekosia:** *Not publicly available yet*
* **Discord:** *Not available*
* **License:** Dual-licensed under **MIT License** (Code & Configurations) & **CC BY-NC 4.0** (Worldbuilding Content & Assets)
* **Show Support:** Send a message to `givesupport@ikkiwp09.com`
* **Contact (Work & Inquiries):** `contact@ikkiwp09.com`
