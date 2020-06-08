## MTK - Read Configuration from driver 
### Overview
For MTK-openwrt, system will maintain a `.dat` file(/etc/wireless/mt7516/mt7516.1.dat) to configure wireless driver.<br>
Will `pci` is read, driver will read this configuration and setup wireless interface.<br>
Normal, Userspace application(iwpriv, 801xd...etc)can get/set wireless configuration from driver via `ioctl`<br>
For example, we can get `802.1X` configuration by send a ioctl request to kerenel.<br>
`RT_ioctl(ioctl_sock, PT_PRIV_IOCTL, buf, len, MainInterfaceName, flags, OID_802_DOT1X_CONFIGURATION)`
### Importation structure
<details><summary>DOT1X_CMM_CONF : 802.1X configuration</summary>
<p>

```c
typedef struct PACKED _DOT1X_CMM_CONF
{
    unsigned int        Length;             // Length of this structure
    unsigned char       mbss_num;           // indicate multiple BSS number
    unsigned int        own_ip_addr;
    unsigned int        own_radius_port;
    unsigned int        retry_interval;
    unsigned int        session_timeout_interval;
    unsigned int        quiet_interval;
    unsigned char       EAPifname[MAX_MBSSID_NUM][IFNAMSIZ];
    unsigned char       EAPifname_len[MAX_MBSSID_NUM];
    unsigned char       PreAuthifname[MAX_MBSSID_NUM][IFNAMSIZ];
    unsigned char       PreAuthifname_len[MAX_MBSSID_NUM];
    DOT1X_BSS_INFO      Dot1xBssInfo[MAX_MBSSID_NUM];
#ifdef RADIUS_ACCOUNTING_SUPPORT
    ACCT_BSS_INFO        AcctBssInfo[MAX_MBSSID_NUM];
#endif /* RADIUS_ACCOUNTING_SUPPORT */
#ifdef RADIUS_MAC_ACL_SUPPORT
    unsigned char RadiusAclEnable[MAX_MBSSID_NUM];
    unsigned int AclCacheTimeout[MAX_MBSSID_NUM];
#endif /* RADIUS_MAC_ACL_SUPPORT */
} DOT1X_CMM_CONF, *PDOT1X_CMM_CONF;
```
</p></details>

### Process
#### Configuration Set
* `RTMPReadParametersHook()`-> `RTMPSetProfileParameter()`-> `ReadSecurityParameterFromFile()` -> `ReadRadiusParameterFromFile()`
#### Configuration Get
* After `mt_wifi` receive `RT_PRIV_IOCTL/OID_802_DOT1X_CONFIGURATION` request from userspace application(801xd), driver will call `Dot1xIoctlQueryRadiusConf()` to handle this request.
*  

