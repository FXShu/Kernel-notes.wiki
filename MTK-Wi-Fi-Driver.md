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
* Calling `net_device->net_device_ops->ndo_open` which point to function `main_virtual_if_open()` (which be assigned at RtmpPhyNetDevInit())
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
