# WiFiScan
Scanner and parser for wireless networks. Run by systemd and registered with consul as a service.

## Python WiFi Scanner
### Overview
**Requires:** python 2.7, python-elasticsearch, and a wireless card capable of scanning.

The integrated Python Scanner (`py-scanner`) allows to scanning and parsing:
* SSID
* Encryption
* MAC Address
* Channel
* Frequency (GHz)
* Signal (dBm)
* Quality (70)
* Last Beacon (ms ago)

The result are sent to centralized log data ELK via python-requests.

### Usage
For usage just run as root to give python scanner privilege using wireless card for scanning.
```
# iwlist wlan0 scan | ./client/py-scanner/wiscan.py
```
or
```
# ./client/py-scanner/startscan.sh
```