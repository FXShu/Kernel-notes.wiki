### Module
* cfg80211 : used to configure and manage wireless device, work with `FullMAC`, `mac80211` and `nl80211` (kernel space)
* mac80211 : framework of driver development of `SoftMAC` wireless device.(kernel space)
* nl80211 : define the interaction with `Netlink` socket.
* WNIC : Wireless Networking Interface Controller.
* MLME : MAC Layer Management Entity, used to manage MAC layer status mechanical.
* SoftMAC : Software implement of `MLME`, `mac80211` provide a API of wireless device driver for `SoftMAC`, `SoftMAC` device support `802.11` frame management by software, including parse and produce `802.11` frame.

### Architecture
![linux_kernel_wireless_architecture](https://user-images.githubusercontent.com/47552599/81519193-fc7fa500-9372-11ea-9582-ac6fcca1994a.png)
