### Router identifier

* Mode: WRT54GS v.2
* Serial No: CGN30E414841
* Mac Address: 00:13:10:83:01:79
* Ownership ID: FF9425N3
* Device ID: SHQW2UGH

### Restore Factory Defaults

See <https://routers-reset.info/blog/routers/hard-reset-linksys-wrt54g/>

### Configure Router

Connect to <http://192.168.1.1/> (default login: `admin`, default password: `admin`)

#### Setup > Basic Setup

Internet Setup

* Internet Connection Type: Automatic Configuration - DHCP
* Router name: kuruho
* Host Name: (none)
* Domain Name: (none)
* MTU: Auto
* Size: 1500

Network Setup

Router IP

* Local IP Address: 192.168.40.1
* Subnet Mask: 255.255.255.0

Network Address Server Settings (DHCP)

* DHCP Server: Enable
* Starting IP Address: 192.168.40.100
* Maximum Number of DHCP Users: 50

Time Setting

* Time Zone: (GMT+01:00) France, Germany, Italy
* Automatically adjust clock for daylight saving changes: Yes

Save settings, then browse <http://192.168.40.1>

#### Wireless > Basic Wireless Settings

* Wireless Network Mode: Mixed
* Wireless Network Name (SSID): `kuruho`
* Wireless Channel: ?
* Wireless SSID Broadcast: Enable

#### Wireless > Wireless Security

* Security Mode: WPA2 Personal
* WPA Algorithms: TKIP+AES
* WPA Shared Key: `xxxx` (see Telegram)
* Group Key Renewal: 3600 seconds

then click "Save Settings"

#### Administration > Management

Router Password

Local Router Access

* Router Password: `xxxx`

Web Access

* Access Server: HTTP
* Wireless Access Web: Enable

Remote Router Access: Disable

UPnP: Enable

<!-- EOF -->