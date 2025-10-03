# VPN Hands-On: Setup and Testing

This file will guide you through using a VPN, checking your privacy, and understanding the impact on your network. All screenshots referenced are in the `Screenshots/` folder.

---

## 1. VPN Installation and Login

I used **ProtonVPN (Free Tier)** for this task.  

1. Sign up for a free account at [ProtonVPN](https://protonvpn.com/).
2. Download and install the VPN client for Windows.
3. Log in using your ProtonVPN credentials.

---

## 2. Connecting to a VPN Server

1. Choose a server location. For this test, I connected to the **Netherlands** server.
2. Select the **WireGuard TCP protocol** for the connection.
3. Click “Connect” and wait until the VPN client shows it is connected.

**Screenshot reference:**  
- `Screenshots/VPN Connected.png` – VPN connected to Netherlands server.

---

## 3. Verifying VPN Connection

To make sure your VPN is working:

1. Visit [https://whatismyipaddress.com/].
2. Check your **IP address** and **location**.
3. Ensure it shows the VPN server IP and not your real IP.
4. Then visit [https://ipleak.net/]
5. Confirm your DNS is not leaking (shows VPN DNS, not your ISP DNS).

**Screenshot references:**  
- `Screenshots/IP address check.png` – Ensure VPN connection.  
- `Screenshots/DNS Leak Check.png` – VPN DNS correctly applied, no leaks.

---

## 4. Browsing Test

1. Open a website like [https://tryhackme.com](https://tryhackme.com) to confirm normal browsing works.
2. VPN encrypts all traffic between your device and the VPN server.

---

## 5. Speed Test Comparison

To observe the effect of VPN on internet speed:

1. Go to [https://www.speedtest.net].
2. Record your **download and upload speeds** with VPN **enabled** and **disabled**.

**Observed results:**  
- VPN enabled: Download = 23.45 Mbps, Upload = 27.75 Mbps  
- VPN disabled: Download = 30.54 Mbps, Upload = 28.89 Mbps  

**Screenshot references:**  
- `Screenshots/Speed Test VPN Enabled.png`  
- `Screenshots/Speed Test VPN Disabled.png`

> Minor speed drop is expected due to encryption overhead.

---

## 6. Observations and Notes

- Your real IP is hidden; websites only see the VPN server IP.
- Your ISP cannot read your traffic; everything is encrypted.
- Speed may slightly reduce because of tunneling and encryption.
- VPN protects your privacy, but some websites may block VPN traffic.

---

## 7. Benefits and Limitations (Summary)

**Benefits:**

- Protects online privacy.
- Hides your IP address.
- Safe to use on public Wi-Fi.
- Can bypass geo-restrictions.

**Limitations:**

- Slightly slower internet speeds.
- Free VPNs may have limited servers or bandwidth.
- VPN does not make you 100% anonymous online.
- Some websites detect VPNs and may block access.

---

## 8. Key Takeaways

1. VPNs create a private tunnel between your device and the VPN server.
2. All traffic is encrypted and IP is masked.
3. Always check for **DNS leaks** to ensure privacy.
4. Use a trusted VPN service with a clear privacy policy.
5. Expect minor speed differences when connected to a VPN.

