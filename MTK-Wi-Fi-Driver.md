## MTK Wi-Fi Driver

### Important structure
<details><summary>RTMP_OS_NETDEV_OP_HOOK</summary>
<p>

```c
typedef struct _RTMP_OS_NETDEV_OP_HOOK {
    void *open;
    void *stop;
    void *xmit;
    void *ioctl;
    void *get_stats;
    void *priv;
    void *get_wstats;
    void *iw_handler;
    void *wdev;
    void priv_flags;
    unsigned char devAddr[6];
    unsigned cahr devName[16];
    unsigned char needProtcted;
} RTMP_OS_NETDEV_OP_HOOK, *PRTMP_OS_NETDEV_OP_HOOK;
```
</p></details>

#### MGMT
<details><summary>CmdQ</summary>
<p>

```c
typedef struct _CmdQElmt {
    UINT command;
    PVOID buffer;
    ULONG bufferlength;
    BOOLEAN CmdFromNdis;
    BOOLEAN SetOperation;
#ifdef DBG_STARVATION
    struct starv_dbg starv;
#endif
    struct _CmdQElmt *next;
} CmdQElmt, *PCmdQElmt;
```
```c
typedef struct _CmdQ {
    UINT size;
    CmdQElmt *head;
    CmdQElmt *tail;
    UINT32 CmdQstate;
#ifdef DBG_STRAVATION
    struct starv_dbg_block block;
#endif /* DBG_STRAVATION */
} CmdQ, *PCmdQ;
```
</p></details>


### Process
#### After Install kernel module(mt_wifi.ko)
* calling `rt_pci_probe` to configure PCI device action
    <details><summary>rt_pci_probe : Calling when kernel module is installed</summary>
    <p>
 
    ```c
    static int DEVINIT rt_pci_probe(struct pci_dev *pdev, const struct pci_device_id *pci_id) 
    {
        void *pAd = NULL, *handle;
        struct net_device *net_dev;
        char *print_name;
        unsigned long csr_addr;
        int rv = 0;
        RTMP_OS_NETDEV_OP_HOOK netDevHook;
        unsigned long OpMode;
        RT_CMD_PCIE_INIT pci_config;

        MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_TRACE, ("===> %s()\n", __func__));
        /*PCIDevInit============================================== */
        /* wake up and enable device */
        rv = pci_enable_device(pdev);

        if (rv != 0) {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                     ("Enable PCI device failed, errno=%d!\n", rv));
            return rv;
        }
  
    #if (KERNEL_VERSION(2, 5, 0) <= LINUX_VERSION_CODE)
        print_name = (char *)pci_name(pdev);
    #else
        print_name = pdev->slot_name;
    #endif /* LINUX_VERSION_CODE */

    #if defined(PLATFORM_M_STB)
        if (IS_ENABLED(CONFIG_ARM64) && (!IS_ENABLED(CONFIG_ZONE_DMA))) {
            if ((rv = pci_set_dma_mask(pdev, DMA_BIT_MASK(64))) != 0) {
                MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                         ("set DMA mask failed!errno=%d\n", rv));
                return rv;
            }

            if ((rv = pci_set_consistent_dma_mask(pdev, DMA_BIT_MASK(64))) != 0) {
                MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                         ("set DMA consistent mask failed!errno=%d\n", rv));
                return rv;
            }
        }
        else
    #endif
        if (!pci_set_dma_mask(pdev, DMA_BIT_MASK(32))) {
            /*
             * pci_set_consistent_dma_mask() will always be able to set the same
             * or a smaller mask as pci_set_dma_mask()
             */
            pci_set_consistent_dma_mask(pdev, DMA_BIT_MASK(32));
        } else {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                 ("set DMA mask failed!errno=%d\n", rv));
            goto err_out;
        }

        /*msi request*/
    #ifdef CONFIG_WIFI_MSI_SUPPORT
        if (RtmpOsPciMsiEnable(pdev) != 0) {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
             ("Request MSI resource failed, use INTx!\n"));
        }
    #endif /*CONFIG_WIFI_MSI_SUPPORT*/
        rv = pci_request_regions(pdev, print_name);

        if (rv != 0) {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                 ("Request PCI resource failed, errno=%d!\n", rv));
            goto err_out;
        }

        /* map physical address to virtual address for accessing register */
        csr_addr = (unsigned long) ioremap(pci_resource_start(pdev, 0), pci_resource_len(pdev, 0));

        if (!csr_addr) {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                 ("ioremap failed for device %s, region 0x%lX @ 0x%lX\n",
                  print_name, (ULONG)pci_resource_len(pdev, 0),
                  (ULONG)pci_resource_start(pdev, 0)));
            goto err_out_free_res;
        } else {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_TRACE,
                 ("%s: at 0x%lx, VA 0x%lx, IRQ %d.\n",  print_name,
                  (ULONG)pci_resource_start(pdev, 0), (ULONG)csr_addr, pdev->irq));
        }

        /* Set DMA master */
        pci_set_master(pdev);
        /* Allocate RTMP_ADAPTER adapter structure */
        os_alloc_mem(NULL, (UCHAR **)&handle, sizeof(struct os_cookie));

        if (handle == NULL) {
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR,
                 ("%s(): Allocate memory for os handle failed!\n",
                  __func__));
            goto err_out_iounmap;
        }

        memset(handle, 0, sizeof(struct os_cookie));
        ((POS_COOKIE)handle)->pci_dev = pdev;
        ((POS_COOKIE)handle)->pDev = &(pdev->dev);
    #ifdef OS_ABL_FUNC_SUPPORT
        {
            RTMP_PCI_CONFIG PciConfig;

            PciConfig.ConfigVendorID = PCI_VENDOR_ID;
            /* get DRIVER operations */
            RTMP_DRV_OPS_FUNCTION(pRtmpDrvOps, NULL, &PciConfig, NULL);
        }
    #endif /* OS_ABL_FUNC_SUPPORT */
        /* we may need the pdev for allocate structure of "RTMP_ADAPTER" */
        rv = RTMPAllocAdapterBlock(handle, &pAd);

        if (rv != NDIS_STATUS_SUCCESS)
            goto err_out_iounmap;

        RTMP_DRIVER_PCI_CSR_SET(pAd, csr_addr);
        RTMP_DRIVER_PCIE_INIT(pAd, &pci_config, pdev);

        if (pci_config.pci_init_succeed != TRUE)
            goto err_out_free_radev;

        /*NetDevInit============================================== */
        net_dev = RtmpPhyNetDevInit(pAd, &netDevHook);

        if (net_dev == NULL)
            goto err_out_free_radev;

        /* Here are the net_device structure with pci-bus specific parameters. */
        net_dev->irq = pdev->irq;
        net_dev->base_addr = csr_addr;
        pci_set_drvdata(pdev, net_dev);
        /* +++Add by shiang for jeffrey debug */
    #ifdef LINUX
        net_dev->features &= (~NETIF_F_HIGHDMA);
    #endif /* LINUX */
        /* ---Add by shiang for jeffrey debug */
        RTMP_DRIVER_CHIP_PREPARE(pAd);
        /*All done, it's time to register the net device to linux kernel. */
        /* Register this device */
        RTMP_DRIVER_OP_MODE_GET(pAd, &OpMode);
        rv = RtmpOSNetDevAttach(OpMode, net_dev, &netDevHook);

        if (rv)
            goto err_out_free_netdev;

    #ifdef PRE_ASSIGN_MAC_ADDR
        {
            UCHAR mac_addr[MAC_ADDR_LEN];

            RTMP_DRIVER_MAC_ADDR_GET(pAd, &mac_addr[0]);
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_TRACE,
                 ("@%s MAC address: %02x:%02x:%02x:%02x:%02x:%02x\n",
                  __func__, mac_addr[0], mac_addr[1],
                  mac_addr[2], mac_addr[3],
                  mac_addr[4], mac_addr[5]));
            /* Set up the Mac address */
            RtmpOSNetDevAddrSet(OpMode, net_dev, &mac_addr[0], NULL);
        }
    #endif /* PRE_ASSIGN_MAC_ADDR */
    #ifdef INTELP6_SUPPORT
    #ifdef MULTI_INF_SUPPORT
        g_AdapCount++;
        MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_OFF, ("pci probe count=%d\n", g_AdapCount));
    #endif
    #endif
    #ifdef WIFI_DIAG
        DiagCtrlAlloc(pAd);
    #endif
        MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_TRACE, ("<=%s()\n", __func__));
    #ifdef CREATE_ALL_INTERFACE_AT_INIT
    #ifdef MBSS_SUPPORT
            RT28xx_MBSS_Init(pAd, (PNET_DEV)net_dev);
            MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_OFF, ("[ARRIS MOD] MT7615E MBSS 
    Initialized\n"));
    #endif /* MBSS_SUPPORT */
    #endif
        return 0; /* probe ok */
        /* --------------------------- ERROR HANDLE --------------------------- */
    err_out_free_netdev:
        RtmpOSNetDevFree(net_dev);
    #ifdef MEM_ALLOC_INFO_SUPPORT
        {
            UINT32 memalctotal, pktalctotal;

            memalctotal = ShowMemAllocInfo();
            pktalctotal = ShowPktAllocInfo();

            if ((memalctotal != 0) || (pktalctotal != 0)) {
                MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR,
                         ("Error: Memory leak!!\n"));
                ASSERT(0);
            }

            MIListExit(&MemInfoList);
            MIListExit(&PktInfoList);
        }
    #endif /* MEM_ALLOC_INFO_SUPPORT */
    err_out_free_radev:
        /* free RTMP_ADAPTER strcuture and os_cookie*/
        RTMPFreeAdapter(pAd);
    err_out_iounmap:
        iounmap((void *)(csr_addr));
        pci_release_regions(pdev);
    err_out_free_res:
    pci_release_regions(pdev);
    err_out:
        pci_disable_device(pdev);
        MTWF_LOG(DBG_CAT_HIF, CATHIF_PCI, DBG_LVL_ERROR, ("<=== %s() failed with rv = %d!\n",
             __func__, rv));
        return -ENODEV; /* probe fail */
    }
    ```
    </p></details>

    * wake up and enable device by calling `pci_enable_device()`
    * set dma mask 0xffffffff (32bits DMA addressing)
    * 

* calling `RtmpPhyNetDevInit()` to initialize `net_device` structure and `RTMP_OS_NETDEV_OP_HOOK` structure

    <details><summary>RtmpPhyNetDevInit</summary>
    <p>

    ```c
        PNET_DEV RtmpPhyNetDevInit(VOID *pAd, RTMP_OS_NTEDEV_OP_HOOL *pNetDevHook) {
        struct net_device *net_dev = NULL;
        ULONG InfId, OpMode;
    #if defined(CONFIG_CSO_SUPPORT) || defined(CONFIG_TSO_SUPPORT)
        UCHAR flg;
    #endif /* defined(CONFIG_CSO_SUPPORT) || defined(CONFIG_TSO_SUPPORT) */
        RTMP_DRIVER_MAIN_INF_GET(pAd, &InfId);
        /*  net_dev = RtmpOSNetDevCreate(pAd, INT_MAIN, 0, sizeof(struct mt_dev_priv), INF_MAIN_DEV_NAME); */
        RTMP_DRIVER_MAIN_INF_CREATE(pAd, &net_dev);

        if (net_dev == NULL) {
            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR,
                     ("%s(): main physical net device creation failed!\n", __func__));
            return NULL;
        }

        os_zero_mem((unsigned char *)pNetDevHook, sizeof(RTMP_OS_NETDEV_OP_HOOK));
        pNetDevHook->open = main_virtual_if_open;
        pNetDevHook->stop = main_virtual_if_close;
        pNetDevHook->xmit = rt28xx_send_packets;
    #ifdef IKANOS_VX_1X0
        pNetDevHook->xmit = IKANOS_DataFramesTx;
    #endif /* IKANOS_VX_1X0 */
        pNetDevHook->ioctl = rt28xx_ioctl;
        pNetDevHook->priv_flags = InfId; /*INT_MAIN; */
        pNetDevHook->get_stats = RT28xx_get_ether_stats;
        pNetDevHook->needProtcted = FALSE;
    #if (WIRELESS_EXT < 21) && (WIRELESS_EXT >= 12)
        pNetDevHook->get_wstats = rt28xx_get_wireless_stats;
    #endif
        RTMP_DRIVER_OP_MODE_GET(pAd, &OpMode);
        /* put private data structure */
        RTMP_OS_NETDEV_SET_PRIV(net_dev, pAd);

        /* double-check if pAd is associated with the net_dev */
        if (RTMP_OS_NETDEV_GET_PRIV(net_dev) == NULL) {
            RtmpOSNetDevFree(net_dev);
            return NULL;
        }

        RTMP_DRIVER_NET_DEV_SET(pAd, net_dev);
    #if (KERNEL_VERSION(2, 6, 24) > LINUX_VERSION_CODE)
        SET_MODULE_OWNER(net_dev);
    #endif
    #ifdef CONFIG_CSO_SUPPORT
        RTMP_DRIVER_ADAPTER_CSO_SUPPORT_TEST(pAd, &flg);

        if (flg)
            net_dev->features |= NETIF_F_HW_CSUM;

    #endif /* CONFIG_CSO_SUPPORT */
        return net_dev;
    }
    ```
    </p></details>

    * Configure `net_device` private data by calling<br>
    `RTMP_DRIVER_MAIN_INF_GET`, `RTMP_DRIVER_MAIN_INF_CREATE`, <br>
    `RTMP_DRIVER_OP_MODE_GET` and last calling<br> 
    `RTMP_DRIVER_OP_SET_PRIV` to set `net_device` private data.
    * Configure `RTMP_OS_NETDEV_OP_HOOK`
* calling `RtmpOSNetDevAttach()` to register `net_device` to kernel
    <details><summary>RtmpOSNetDevAttach</summary>
    <p>

    ```c
    int RtmpOSNetDevAttach(
        IN UCHAR OpMode,
        IN PNET_DEV pNetDev,
        IN RTMP_OS_NETDEV_OP_HOOK * pDevOpHook)
    {
        int ret,
        rtnl_locked = FALSE;
    #if (KERNEL_VERSION(2, 6, 31) <= LINUX_VERSION_CODE)
        struct net_device_ops *pNetDevOps = (struct net_device_ops *)pNetDev->netdev_ops;
    #endif
        MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_TRACE, ("RtmpOSNetDevAttach()--->\n"));

        /* If we need hook some callback function to the net device structrue, now do it. */
        if (pDevOpHook) {
    #ifdef RT_CFG80211_SUPPORT
            RTMP_DRIVER_CFG80211_REGISTER(pNetDev);
    #endif /* RT_CFG80211_SUPPORT */
    #if (KERNEL_VERSION(2, 6, 31) <= LINUX_VERSION_CODE)
            pNetDevOps->ndo_open = pDevOpHook->open;
            pNetDevOps->ndo_stop = pDevOpHook->stop;
            pNetDevOps->ndo_start_xmit = (HARD_START_XMIT_FUNC) (pDevOpHook->xmit);
            pNetDevOps->ndo_do_ioctl = pDevOpHook->ioctl;
    #else
            pNetDev->open = pDevOpHook->open;
            pNetDev->stop = pDevOpHook->stop;
            pNetDev->hard_start_xmit = (HARD_START_XMIT_FUNC) (pDevOpHook->xmit);
            pNetDev->do_ioctl = pDevOpHook->ioctl;
    #endif
    #if (KERNEL_VERSION(2, 6, 18) <= LINUX_VERSION_CODE)
            pNetDev->ethtool_ops = &RALINK_Ethtool_Ops;
    #endif

            /* if you don't implement get_stats, just leave the callback function as NULL, a dummy
             *  function will make kernel panic.
             */
            if (pDevOpHook->get_stats)
    #if (KERNEL_VERSION(2, 6, 31) <= LINUX_VERSION_CODE)
                pNetDevOps->ndo_get_stats = pDevOpHook->get_stats;

    #else
                pNetDev->get_stats = pDevOpHook->get_stats;
    #endif
            /* OS specific flags, here we used to indicate if we are virtual interface */
            /*      pNetDev->priv_flags = pDevOpHook->priv_flags; */
            RT_DEV_PRIV_FLAGS_SET(pNetDev, pDevOpHook->priv_flags);
    #if (WIRELESS_EXT < 21) && (WIRELESS_EXT >= 12)
            /*      pNetDev->get_wireless_stats = rt28xx_get_wireless_stats; */
            pNetDev->get_wireless_stats = pDevOpHook->get_wstats;
    #endif
    #ifdef CONFIG_APSTA_MIXED_SUPPORT
    #if WIRELESS_EXT >= 12

            if (OpMode == OPMODE_AP)
                pDevOpHook->iw_handler = &rt28xx_ap_iw_handler_def;

    #endif /*WIRELESS_EXT >= 12 */
    #endif /* CONFIG_APSTA_MIXED_SUPPORT */
    #ifdef CONFIG_WIRELESS_EXT

            if (pDevOpHook->iw_handler)
                pNetDev->wireless_handlers = pDevOpHook->iw_handler;

    #endif /* CONFIG_WIRELESS_EXT */
            /* copy the net device mac address to the net_device structure. */
            os_move_mem(pNetDev->dev_addr, &pDevOpHook->devAddr[0],
                        MAC_ADDR_LEN);
            rtnl_locked = pDevOpHook->needProtcted;
        }

    #if (KERNEL_VERSION(2, 6, 24) <= LINUX_VERSION_CODE)
    #if (KERNEL_VERSION(2, 6, 31) <= LINUX_VERSION_CODE)
         pNetDevOps->ndo_validate_addr = NULL;
        /*pNetDev->netdev_ops = ops; */
    #else
        pNetDev->validate_addr = NULL;
    #endif
    #endif

        if (rtnl_locked)
            ret = register_netdevice(pNetDev);
        else
            ret = register_netdev(pNetDev);

        netif_stop_queue(pNetDev);
        MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_TRACE, ("<---RtmpOSNetDevAttach(), ret=%d\n", ret));

        if (ret == 0)
            return NDIS_STATUS_SUCCESS;
        else
            return NDIS_STATUS_FAILURE;
    }
    ```
    </p></details>

    * use RTMP_OS_NETDEV_OP_HOOK (configure at RtmpPhyNetDevInit()) to configure `net_device_ops`'s hook function(ndo_open, ndo_stop...etc) of `net_device` structure
    * Assign `rt28xx_ap_iw_handler_def` to `struct iw_handler_def  wireless_handler` of `net_device` <br>
(**I am not really sure, but the array `private_args` of `rt28xx_ap_iw_handler_def` is look like handle ioctl request ?**)
    * calling `register_netdevice()` to register configured net_device to kernel.
#### After setup device interface(ifconfig ${interface_name} up)
* Calling `net_device->net_device_ops->ndo_open` which point to function `main_virtual_if_open()`<br>(which be assigned at RtmpPhyNetDevInit())
    <details><summary>main_virtual_if_open</summary>
    <p>

    ```c
    int main_virtual_if_open(struct net_device *net_dev)
    {
        VOID *pAd = NULL;

        MTWF_LOG(DBG_CAT_AP, DBG_SUBCAT_ALL, DBG_LVL_OFF, ("%s: ===> %s\n",
            RTMP_OS_NETDEV_GET_DEVNAME(net_dev), __func__));

        GET_PAD_FROM_NET_DEV(pAd, net_dev);

        if (pAd == NULL)
            return 0;

    #ifdef IFUP_IN_PROBE

        while (RTMP_DRIVER_IOCTL_SANITY_CHECK(pAd, NULL) != NDIS_STATUS_SUCCESS) {
            OS_WAIT(10);
            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_TRACE, ("Card not ready, NDIS_STATUS_SUCCESS!\n"));
        }

    #else
    #ifdef CONFIG_AP_SUPPORT
    #ifdef RT_CFG80211_SUPPORT
        RTMP_DRIVER_AP_MAIN_OPEN(pAd);
    #endif
    #endif /*CONFIG_AP_SUPPORT*/

        if (VIRTUAL_IF_INIT(pAd, net_dev) != 0)
            return -1;

        if (VIRTUAL_IF_UP(pAd, net_dev) != 0)
            return -1;

    #endif /* IFUP_IN_PROBE */
    #ifdef CONFIG_AP_SUPPORT
    #ifdef CONFIG_LED_ACTIVITY_ON_MAIN_MBSS
        RTMPSetLED(pAd, LED_LINK_DOWN);     /* Set solid led on */
    #endif /* CONFIG_LED_ACTIVITY_ON_MAIN_MBSS */
    #endif /* CONFIG_AP_SUPPORT */
        RT_MOD_INC_USE_COUNT();
        RT_MOD_HNAT_REG(net_dev);
        netif_start_queue(net_dev);
        netif_carrier_on(net_dev);
        netif_wake_queue(net_dev);
        return 0
    }
    ```
    </p></details>

    * **calling `RTMP_DRIVER_AP_MAIN_OPEN()`** ...
    * calling `VIRTUAL_IF_INIT()` to send `CMD_RTPPRIV_IOCTL_VIRTUAL_INF_INIT` ioctl request (**to who?**) <br>
and the receiver will execute function `virtual_if_init_handler()`
    <details><summary>virtual_if_init_handler</summary>
    <p>
       
    ```c
    INT virtual_if_init_handler(VOID *dev)
    {
        struct net_device *net_dev = (struct net_device *)dev;
        struct _RTMP_ADAPTER *pAd = NULL;
        int retval = 0;

        GET_PAD_FROM_NET_DEV(pAd, net_dev);

        if (pAd == NULL) {
            retval = -1;
            return retval;
        }

        if (VIRTUAL_IF_NUM(pAd) == 0) {
            VIRTUAL_IF_INC(pAd);

    #ifdef MT_DFS_SUPPORT
            /* Update bInitMbssZeroWait  */
            UPDATE_MT_INIT_ZEROWAIT_MBSS(pAd, TRUE);
    #endif /* MT_DFS_SUPPORT */

            /* must use main net_dev */
            if (mt_wifi_open(pAd->net_dev) != 0) {
                VIRTUAL_IF_DEC(pAd);
                MTWF_LOG(DBG_CAT_CFG, DBG_SUBCAT_ALL, DBG_LVL_TRACE,
                         ("mt_wifi_open return fail!\n"));
                return NDIS_STATUS_FAILURE;
            }
        } else
            VIRTUAL_IF_INC(pAd);

        return retval;
    }
    ```
    </p></details>

    * calling `mt_wifi_open()` to open Wi-Fi interface
    <details><summary>mt_wifi_open</summary>
    <p>

    ```c
    mt_wifi_open(VOID *dev)
    {
        struct net_device *net_dev = (struct net_device *)dev;
        VOID *pAd = NULL;
        int retval = 0;
        ULONG OpMode;

        if (sizeof(ra_dma_addr_t) < sizeof(dma_addr_t))
            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR, ("Fatal error for DMA address size!!!\n"));

        GET_PAD_FROM_NET_DEV(pAd, net_dev);

        if (pAd == NULL) {
            /* if 1st open fail, pAd will be free; */
            /*   So the net_dev->priv will be NULL in 2rd open */
            return -1;
        }

        RTMP_DRIVER_MCU_SLEEP_CLEAR(pAd);
        RTMP_DRIVER_OP_MODE_GET(pAd, &OpMode);
    #if WIRELESS_EXT >= 12

        /*  if (RT_DEV_PRIV_FLAGS_GET(net_dev) == INT_MAIN) */
        if (RTMP_DRIVER_MAIN_INF_CHECK(pAd, RT_DEV_PRIV_FLAGS_GET(net_dev)) == NDIS_STATUS_SUCCESS) {
    #ifdef CONFIG_APSTA_MIXED_SUPPORT

            if (OpMode == OPMODE_AP)
                net_dev->wireless_handlers = (struct iw_handler_def *) &rt28xx_ap_iw_handler_def;

    #endif /* CONFIG_APSTA_MIXED_SUPPORT */
        }

    #endif /* WIRELESS_EXT >= 12 */
        /* load_dev_l1profile should prior to RTMPPreReadProfile, for get_l2_profile() access data updated */
        if (load_dev_l1profile(pAd) == NDIS_STATUS_SUCCESS)
            MTWF_LOG(DBG_CAT_CFG, DBG_SUBCAT_ALL, DBG_LVL_OFF, ("load l1profile succeed!\n"));
        else
            MTWF_LOG(DBG_CAT_CFG, DBG_SUBCAT_ALL, DBG_LVL_OFF, ("load l1profile failed!\n"));
        /*system up hook point should before interrupt register*/
    #ifdef WHNAT_SUPPORT
        RTMPPreReadProfile(pAd);
    #endif /*WHNAT_SUPPORT*/
        WLAN_HOOK_CALL(WLAN_HOOK_SYS_UP, pAd, NULL);
        /*
         *  Request interrupt service routine for PCI device
         *  register the interrupt routine with the os
         *
         *  AP Channel auto-selection will be run in mt_wifi_init(),
         *  so we must reqister IRQ hander here.
         */
        RtmpOSIRQRequest(net_dev);
        /* Init IRQ parameters stored in pAd */
        /*  rtmp_irq_init(pAd); */
        RTMP_DRIVER_IRQ_INIT(pAd);

        /* Chip & other init */
        if (mt_wifi_init(pAd, mac, hostname) == FALSE)
            goto err;

    #ifdef MBSS_SUPPORT
        /*
         *  the function can not be moved to RT2860_probe() even register_netdev()
         *  is changed as register_netdevice().
         *  Or in some PC, kernel will panic (Fedora 4)
         */
    #if defined(P2P_APCLI_SUPPORT) || defined(RT_CFG80211_P2P_SUPPORT) || defined(CFG80211_MULTI_STA)
    #else
    #ifndef CREATE_ALL_INTERFACE_AT_INIT
            RT28xx_MBSS_Init(pAd, net_dev);
    #endif
    #endif /* P2P_APCLI_SUPPORT || RT_CFG80211_P2P_SUPPORT || CFG80211_MULTI_STA */
    #endif /* MBSS_SUPPORT */
    #ifdef WDS_SUPPORT
        RT28xx_WDS_Init(pAd, net_dev);
    #endif /* WDS_SUPPORT */
    #ifdef APCLI_SUPPORT
    #if defined(RT_CFG80211_P2P_CONCURRENT_DEVICE) ||  defined(P2P_APCLI_SUPPORT) || defined(CFG80211_MULTI_STA)
    #else
        RT28xx_ApCli_Init(pAd, net_dev);
    #endif /* RT_CFG80211_P2P_CONCURRENT_DEVICE || P2P_APCLI_SUPPORT || CFG80211_MULTI_STA */
    #endif /* APCLI_SUPPORT */
    #ifdef SNIFFER_SUPPORT
        RT28xx_Monitor_Init(pAd, net_dev);
    #endif /* SNIFFER_SUPPORT */
    #ifdef RT_CFG80211_SUPPORT
    #ifdef CFG80211_MULTI_STA
        RTMP_CFG80211_MutliStaIf_Init(pAd);
    #endif /* CFG80211_MULTI_STA */
    #else
    #endif /* RT_CFG80211_SUPPORT */
    #ifdef LINUX
    #ifdef RT_CFG80211_SUPPORT
        RTMP_DRIVER_CFG80211_START(pAd);
    #endif /* RT_CFG80211_SUPPORT */
    #endif /* LINUX */
        RTMPDrvOpen(pAd);
    #ifdef VENDOR_FEATURE2_SUPPORT
        MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR,
                 ("Number of Packet Allocated in open = %lu\n", OS_NumOfPktAlloc));
        MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR,
                 ("Number of Packet Freed in open = %lu\n", OS_NumOfPktFree));
    #endif /* VENDOR_FEATURE2_SUPPORT */
    #ifdef RTMP_UDMA_SUPPORT
        retval = mt_udma_register(pAd, net_dev);
        MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR,
            ("Udma Registration %s\n", (retval == 0) ? "Success" : "Failed"));
    #endif/*RTMP_UDMA_SUPPORT*/

    #ifdef WIFI_DIAG
        DiagProcInit(pAd);
    #endif

        return retval;
    err:
        RTMP_DRIVER_IRQ_RELEASE(pAd);
        return -1;
    }
    ```
    </p></details> 

    * calling `RtmpOSIRQRequest()` to register hardware interruption service
    * calling `mt_wifi_init()` to initialize driver and read configuration
        <details><summary>mt_wifi_init</summary>
        <p>
        
        ```c
        int mt_wifi_init(VOID *pAdSrc, RTMP_STRING *pDefaultMac, RTMP_STRING *pHostName)
        {
            RTMP_ADAPTER *pAd = (RTMP_ADAPTER *)pAdSrc;
            NDIS_STATUS Status;
            /* UCHAR EDCCACtrl; */
            UCHAR ucBandIdx = 0;
            struct _RTMP_CHIP_CAP *cap = NULL;
            POS_COOKIE pObj = (POS_COOKIE)pAd->OS_Cookie;
            struct wifi_dev *wdev = NULL;
            UCHAR BandIdx;
            CHANNEL_CTRL *pChCtrl;
            CHANNEL_CTRL *pChCtrl_hwband1;

            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_TRACE, ("\x1b[1;33m [mt_wifi_init] Test - pObj->ioctl_if = %d, pObj->ioctl_if_type = %d \x1b[m \n", pObj->ioctl_if, pObj->ioctl_if_type));
        #ifdef CONFIG_AP_SUPPORT
            IF_DEV_CONFIG_OPMODE_ON_AP(pAd) {
                wdev = &pAd->ApCfg.MBSSID[MAIN_MBSSID].wdev;
            }
        #endif
            if (!wdev) {
                MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR, ("[mt_wifi_init] wdev == NULL\n"));
                return FALSE;
            }
        #ifdef CONFIG_RECOVERY_ON_INTERRUPT_MISS
        #ifdef INTELP6_SUPPORT
            /*To many continuous soft reboot on puma6 plateform makes HW to go in unstabe state and
              * driver fails to communicate with FW. Reset PCI funtionality at first place
            */
            {
                struct pci_dev *pdev = NULL;

                POS_COOKIE obj = (POS_COOKIE)pAd->OS_Cookie;

                pdev = obj->pci_dev;
                pci_reset_function(pdev);
                pAd->ErrRecoveryCheck = 0;

            }
        #endif
        #endif
            BandIdx = HcGetBandByWdev(wdev);
            pChCtrl = hc_get_channel_ctrl(pAd->hdev_ctrl, BandIdx);
            pChCtrl_hwband1 = hc_get_channel_ctrl(pAd->hdev_ctrl, 1);

            cap = hc_get_chip_cap(pAd->hdev_ctrl);
        #ifdef CONFIG_FWOWN_SUPPORT
            DriverOwn(pAd);
        #endif
            mt_chip_info_show(pAd);

            /* TODO: shiang-usw, need to check this for RTMP_MAC */
            /* Disable interrupts here which is as soon as possible*/
            /* This statement should never be true. We might consider to remove it later*/
            if (RTMP_TEST_FLAG(pAd, fRTMP_ADAPTER_INTERRUPT_ACTIVE))
                RTMP_ASIC_INTERRUPT_DISABLE(pAd);

            /* reset Adapter flags */
            RTMP_CLEAR_FLAGS(pAd);
            rtmp_hif_data_init(pAd);

            /*for software system initialize*/
            if (rtmp_sys_init(pAd, pHostName) != TRUE)
                goto err2;

            Status = WfInit(pAd);

            if (Status != NDIS_STATUS_SUCCESS) {
                MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR, ("WfInit faild!!, ret=%d, cap=%p\n", Status, cap));
                goto err2;
            }

            /* initialize MLME*/
            Status = MlmeInit(pAd);

            if (Status != NDIS_STATUS_SUCCESS) {
                MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR, ("MlmeInit failed, Status[=0x%08x]\n", Status));
                goto err3;
            }

            RTMP_SET_FLAG(pAd, fRTMP_ADAPTER_INTERRUPT_REGISTER_TO_OS);
        #ifdef CCK_LQ_SUPPORT
            if ((IS_MT7615(pAd)) && (pAd->CommonCfg.cfg_wmode & WMODE_B)) {
                /* Configure HW to send RXV frame to driver */
                MtAsicSetMacTxRx(pAd, ASIC_MAC_TXRX_RXV, TRUE, 0);
                MtAsicSetMacTxRx(pAd, ASIC_MAC_TXRX_RXV, TRUE, 1);
            }
        #endif

        #if defined(OFFCHANNEL_SCAN_FEATURE) || defined(NF_SUPPORT) || defined(NEIGHBORING_AP_STAT)
                MAC_IO_WRITE32(pAd, 0x12234, 0x07000000);
                MAC_IO_WRITE32(pAd, PHY_BAND0_PHYMUX_5, 0x50DC10); /* Enabling IPI for Band 0 */
        #ifdef DBDC_MODE
                if (pAd->CommonCfg.dbdc_mode) {
                    MAC_IO_WRITE32(pAd, 0x12a2c, 0x00000020);
                    MAC_IO_WRITE32(pAd, PHY_BAND1_PHYMUX_5, 0x50DC10); /* Enabling IPI for Band 1 */
                }
        #endif
        #endif
        #ifdef OFFCHANNEL_SCAN_FEATURE
                NdisAllocateSpinLock(pAd, &pAd->ScanCtrl.NF_Lock);
        #endif

            NICInitializeAsic(pAd);
        #ifdef LED_CONTROL_SUPPORT
            /* Send LED Setting to MCU */
            RTMPInitLEDMode(pAd);
        #endif /* LED_CONTROL_SUPPORT */
            tx_pwr_comp_init(pAd);
        #ifdef WIN_NDIS

            /* Patch cardbus controller if EEPROM said so. */
            if (pAd->bTest1 == FALSE)
                RTMPPatchCardBus(pAd);

        #endif /* WIN_NDIS */
        #ifdef IKANOS_VX_1X0
            VR_IKANOS_FP_Init(pAd->ApCfg.BssidNum, pAd->PermanentAddress);
        #endif /* IKANOS_VX_1X0 */
        #ifdef CONFIG_ATE
            rtmp_ate_init(pAd);
        #endif /*CONFIG_ATE*/
            /* Microsoft HCT require driver send a disconnect event after driver initialization.*/
            /* STA_STATUS_CLEAR_FLAG(pStaCfg, fSTA_STATUS_MEDIA_STATE_CONNECTED); */
            OPSTATUS_CLEAR_FLAG(pAd, fOP_AP_STATUS_MEDIA_STATE_CONNECTED);
            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_TRACE, ("NDIS_STATUS_MEDIA_DISCONNECT Event B!\n"));
        #ifdef SMART_CARRIER_SENSE_SUPPORT
            SCS_init(pAd);
        #endif /* SMART_CARRIER_SENSE_SUPPORT */
            RTMPIoctlRvRDebug_Init(pAd);
        #ifdef MAC_INIT_OFFLOAD
            AsicSetMacTxRx(pAd, ASIC_MAC_TXRX, TRUE);
        #endif /*MAC_INIT_OFFLOAD*/
        #ifdef CONFIG_AP_SUPPORT
            RT_CONFIG_IF_OPMODE_ON_AP(pAd->OpMode) {
                rtmp_ap_init(pAd);
            }
        #endif
            /*SW prepare done, enable system ready*/
            mt_sys_ready(pAd);
        #ifdef DYNAMIC_VGA_SUPPORT

            if (pAd->CommonCfg.lna_vga_ctl.bDyncVgaEnable)
                dynamic_vga_enable(pAd);

        #endif /* DYNAMIC_VGA_SUPPORT */

            /* Set PHY to appropriate mode and will update the ChannelListNum in this function */

            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_TRACE, ("\x1b[1;33m [mt_wifi_init] Test - BandIdx = %d, pChCtrl->ChListNum = %d, pChCtrl_hwband1->ChListNum = %d \x1b[m \n", BandIdx, pChCtrl->ChListNum, pChCtrl_hwband1->ChListNum));

            /* TBD: if (pChCtrl->ChListNum == 0) { */
            if (0) {
                MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR,
                         ("Wrong configuration. No valid channel found. Check \"ContryCode\" and \"ChannelGeography\" setting.\n"));
                goto err3;
            }

        #ifdef UAPSD_SUPPORT
            UAPSD_Init(pAd);
        #endif /* UAPSD_SUPPORT */
            /* assign function pointers*/
        #ifdef MAT_SUPPORT
            /* init function pointers, used in OS_ABL */
            RTMP_MATOpsInit(pAd);
        #endif /* MAT_SUPPORT */
        #ifdef STREAM_MODE_SUPPORT
            AsicStreamModeInit(pAd);
        #endif /* STREAM_MODE_SUPPORT */
        #ifdef MT_WOW_SUPPORT
            ASIC_WOW_INIT(pAd);
        #endif
        #ifdef USB_IOT_WORKAROUND2
            pAd->bUSBIOTReady = TRUE;
        #endif
        #ifdef CONFIG_AP_SUPPORT
            AutoChSelInit(pAd);
        #endif /* CONFIG_AP_SUPPORT */
        #ifdef REDUCE_TCP_ACK_SUPPORT
            ReduceAckInit(pAd);
        #endif

            /* Trigger MIB counter update */
            for (ucBandIdx = 0; ucBandIdx < DBDC_BAND_NUM; ucBandIdx++)
                pAd->OneSecMibBucket.Enabled[ucBandIdx] = TRUE;

            pAd->MsMibBucket.Enabled = TRUE;
            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_OFF, ("<==== mt_wifi_init, Status=%x\n", Status));
        #if defined(TXBF_SUPPORT) && defined(MT_MAC) && (!defined(MT7636))
            TxBfModuleEnCtrl(pAd);

            mt_Trigger_Sounding_Packet(pAd,
                                       TRUE,
                                       0,
                                       BF_PROCESSING,
                                       0,
                                       NULL);
            AsicTxBfHwEnStatusUpdate(pAd,
                                     pAd->CommonCfg.ETxBfEnCond,
                                     pAd->CommonCfg.RegTransmitSetting.field.ITxBfEn);
        #ifdef TXBF_DYNAMIC_DISABLE
            pAd->CommonCfg.ucAutoSoundingCtrl = 0;/* After interface down up, BF disable will be cancelled */
        #endif /* TXBF_DYNAMIC_DISABLE */
        #endif /* TXBF_SUPPORT */

            /* EDCCA support */
            /* EDCCACtrl = GetEDCCASupport(pAd); */

            for (ucBandIdx = 0; ucBandIdx < DBDC_BAND_NUM; ucBandIdx++) {
                /* pAd->CommonCfg.ucEDCCACtrl[BandIdx] = EDCCACtrl; */
                EDCCACtrlCmd(pAd, ucBandIdx, pAd->CommonCfg.ucEDCCACtrl[ucBandIdx]);
            }
        #ifdef FTM_SUPPORT
            TmrCtrl(pAd, TMR_INITIATOR, cap->TmrHwVer);
        #endif
            return TRUE;
        err3:
            MlmeHalt(pAd);
            RTMP_AllTimerListRelease(pAd);
        err2:
            rtmp_sys_exit(pAd);
            MTWF_LOG(DBG_CAT_INIT, DBG_SUBCAT_ALL, DBG_LVL_ERROR, ("!!! mt_wifi_init  fail !!!\n"));
            return FALSE;
        }
        ```
        </p></details>

        * calling `rtmp_sys_init()` to initialize software system
        * calling `MlmeInit`
    * calling `RTMPDrvOpen()` to enable terminate and hardware button

