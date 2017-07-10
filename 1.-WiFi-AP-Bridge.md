The specificity of my setup, is that the Raspberry won’t be a router but a bridge. DHCP is thus delegated to the main ADSL router and all devices connected to the AP will appear on the same network than other devices. The instructions below are based on a fresh Raspbian lite install so that it can be reproduced easily.

### Installation
Quick installation just run these code as root:
```
# ./wifiAP/APBridge.sh
# reboot
```
The script above will automatically perform:
* Enable ip_forward in the kernel `/etc/sysctl.conf`
* Modified `/etc/network/interfaces`
* Create hostapd configuration `/etc/hostapd/hostapd.conf`