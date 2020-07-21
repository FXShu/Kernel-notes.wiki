### Driver framework
For various driver, Linux provide a framework to help chip vendor to build they're own driver.<br>
Vendor can implement driver by calling xxx_register_driver(xxx is type of device)<br>
For PCI device, calling `pci_regsiter_driver()` to register driver to kernel.<br>
Vendor just need to filling linux define structure, register the structure to kernel and the driver will work.<br>
### Important structure
<details><summary>pci_driver</summary>
<p>

```c
struct pci_driver {
    struct list_head    node;
    const char      *name;
    const struct pci_device_id *id_table;   /* Must be non-NULL for probe to be called */
    int  (*probe)(struct pci_dev *dev, const struct pci_device_id *id); /* New device inserted */
    void (*remove)(struct pci_dev *dev);    /* Device removed (NULL if not a hot-plug capable driver) */
    int  (*suspend)(struct pci_dev *dev, pm_message_t state);   /* Device suspended */
    int  (*resume)(struct pci_dev *dev);    /* Device woken up */
    void (*shutdown)(struct pci_dev *dev);
    int  (*sriov_configure)(struct pci_dev *dev, int num_vfs); /* On PF */
    const struct pci_error_handlers *err_handler;
    const struct attribute_group **groups;
    struct device_driver    driver;
    struct pci_dynids   dynids;
}
```
</p></details>

<details><summary>device_driver : basic driver, each generic device driver(SD, USB and PCI...etc)will include this structure</summary>
<p>

```c
struct device_driver{
    const char      *name;
    struct bus_type     *bus;

    struct module       *owner;
    const char      *mod_name;  /* used for built-in modules */

    bool suppress_bind_attrs;   /* disables bind/unbind via sysfs */
    enum probe_type probe_type;

    const struct of_device_id   *of_match_table;
    const struct acpi_device_id *acpi_match_table;

    int (*probe) (struct device *dev);
    void (*sync_state)(struct device *dev);
    int (*remove) (struct device *dev);
    void (*shutdown) (struct device *dev);
    int (*suspend) (struct device *dev, pm_message_t state);
    int (*resume) (struct device *dev);
    const struct attribute_group **groups;
    const struct attribute_group **dev_groups;

    const struct dev_pm_ops *pm;
    void (*coredump) (struct device *dev);

    struct driver_private *p;
}
```
* bus : driver belong to which bus.
</p>
</details>

