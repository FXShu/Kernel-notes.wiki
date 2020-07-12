## Broadcom FullMAC wireless device driver

### Overview
Broadcom's opensource FullMAC wireless device driver which called `brcmfmac` release at 2010/09, support AP mode, P2P mode and advance encryption.<br>

`brcmfmac` can driver `PICE` device, `USB` wrieless card and `SD` device by enable kernel config `CONFIG_BRCMFMAC_PCIE`, `CONFIG_BRCMFMAC_USB` and `CONFIG_BRCMFMAC_SDIO`.<br>
###  Important structure
<details><summary>brcmf_sdmmc_driver : sdio_driver structure, define how Broadcom fullMAC device probe and remove when detect device.</summary>
<p>

```c
static struct sdio_driver brcmf_sdmmc_driver = {
    .probe = brcmf_ops_sdio_probe,
    .remove = brcmf_ops_sdio_remove,
    .name = KBUILD_MODNAME,
    .id_table = brcmf_sdmmc_ids,
    .drv = {
        .owner = THIS_MODULE,
        .pm = &brcmf_sdio_pm_ops,
        .coredump = brcmd_dev_coredump,
    },
};
```
</p></details>

### Source code analysis
