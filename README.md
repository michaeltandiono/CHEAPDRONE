# CHEAPDRONE
# Network & IP Configuration Guide (LAN + Drone Wi-Fi)

This guide covers how to configure Ethernet (LAN) and Wi-Fi network adapters on Windows when running a local drone control stack (such as Turbodrone backend/frontend) alongside a home LAN network.

## Common Pitfall: Gateway IP Collision (192.168.1.1)

Many Wi-Fi camera drones use 192.168.1.1 as their default gateway or router IP. If your home LAN (Ethernet) also uses the 192.168.1.x subnet with 192.168.1.1 as the default gateway, Windows may route traffic to the wrong interface.

Example from ipconfig:
* Wi-Fi (Drone): 192.168.1.100, Subnet Mask 255.255.255.0, Default Gateway 192.168.1.1
* Ethernet (LAN): 192.168.1.196, Subnet Mask 255.255.255.0, Default Gateway 192.168.1.1

Note: Replace "Wi-Fi 2" or "Ethernet" with your exact adapter name shown in ipconfig. Run Command Prompt (CMD) as Administrator for all netsh commands below.

---

## 1. Set Static IP for Ethernet (LAN)

Use this if you want a fixed IP address on your Ethernet adapter (make sure the chosen IP does not conflict with other devices on your LAN):

netsh interface ip set address name="Wi-Fi 2" source=dhcp
netsh interface ip set dns name="Wi-Fi 2" source=dhcp
ipconfig /release "Wi-Fi 2"
ipconfig /renew "Wi-Fi 2"

netsh interface set interface name="Wi-Fi 2" admin=disable
netsh interface set interface name="Wi-Fi 2" admin=enable
netsh interface ip set address name="Wi-Fi 2" source=dhcp
ipconfig /renew "Wi-Fi 2"

netsh interface ipv4 set interface "Wi-Fi 2" metric=10

To revert Ethernet back to automatic IP (DHCP):

netsh interface ip set address name="Ethernet" source=dhcp
netsh interface ip set dns name="Ethernet" source=dhcp

---

## 2. Configure Wi-Fi for Drone Connection

1. Power on the drone and connect your Wi-Fi adapter to the drone's SSID (e.g., FLOW-UFO-...).
2. Ensure DHCP is enabled on the Wi-Fi adapter so it obtains an IP from the drone:

netsh interface ip set address name="Wi-Fi 2" source=dhcp
netsh interface ip set dns name="Wi-Fi 2" source=dhcp
ipconfig /renew "Wi-Fi 2"

3. Check the assigned IP and gateway:

ipconfig

4. If the drone's gateway is also 192.168.1.1, lower the interface metric on the Wi-Fi adapter so traffic prioritizes the drone connection while testing:

netsh interface ipv4 set interface "Wi-Fi 2" metric=10

To restore automatic metric after your session:

netsh interface ipv4 set interface "Wi-Fi 2" metric=automatic

---

## 3. Verify Connectivity & Run App

Test reachability to the drone gateway:

ping 192.168.1.1

Once ping responds cleanly, start your backend and frontend services (for example, uvicorn on port 8000 and Vite on port 5173) and open the web UI in your browser.
