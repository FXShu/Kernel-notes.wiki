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
<details><summary>driver_private : private data of driver, don't access it directly</summary>
<p>

```c
struct driver_private {
    struct kobject kobj;
    struct klist klist_devices;
    struct klist_node knode_bus;
    struct module_kobject *mkobj;
    struct device_driver *driver;
}
```
* klist_devices : list of device which use same driver, this list will append when probe new device.
                  for example, driver `ath10k` is a wireless driver for QCA988x family. if kernel detect two 
                  QCA988x device, then the list `klist_devices` of `driver_private` will append this two device.
* knode_bus : a node of bus list, when calling `bus_add_driver()`, this node will be appended to `klist_drivers` of bus.
* driver : a pointer which point to it's owner (device_driver).
</p></details>

### Source Code Analysis
<details><summary>driver_register : register driver to specific bus</summary>
<p>

```c
int driver_register(struct device_driver *drv) {
    int ret;
    struct device_driver *other;

    if (!drv->bus->p) {
        pr_err("Driver '%s' was unable to register with bus_type '%s' because the bus was not initialized.\n",
               drv->name, drv->bus->name);
        return -EINVAL;
    }

    if ((drv->bus->probe && drv->probe) ||
        (drv->bus->remove && drv->remove) ||
        (drv->bus->shutdown && drv->shutdown))
        printk(KERN_WARNING "Driver '%s' needs updating - please use "
            "bus_type methods\n", drv->name);

    other = driver_find(drv->name, drv->bus);
    if (other) {
        printk(KERN_ERR "Error: Driver '%s' is already registered, "
            "aborting...\n", drv->name);
        return -EBUSY;
    }

    ret = bus_add_driver(drv);
    if (ret)
        return ret;
    ret = driver_add_groups(drv, drv->groups);
    if (ret) {
        bus_remove_driver(drv);
        return ret;
    }
    kobject_uevent(&drv->p->kobj, KOBJ_ADD);

    return ret;
}
```
* Check driver existed or not by calling `driver_find()`
* Assign driver private data and append driver to driver list of bus by calling bus_add_driver.
    <details><summary>bus_add_driver</summary>
    <p>

    ```c
    int bus_add_driver(struct device_driver *drv)
    {
        struct bus_type *bus;
        struct driver_private *priv;
        int error = 0;

        bus = bus_get(drv->bus);
        if (!bus)
            return -EINVAL;

        pr_debug("bus: '%s': add driver %s\n", bus->name, drv->name);

        priv = kzalloc(sizeof(*priv), GFP_KERNEL);
        if (!priv) {
            error = -ENOMEM;
            goto out_put_bus;
        }
        klist_init(&priv->klist_devices, NULL, NULL);
        priv->driver = drv;
        drv->p = priv;
        priv->kobj.kset = bus->p->drivers_kset;
        error = kobject_init_and_add(&priv->kobj, &driver_ktype, NULL,
                    "%s", drv->name);
        if (error)
            goto out_unregister;

        klist_add_tail(&priv->knode_bus, &bus->p->klist_drivers);
        if (drv->bus->p->drivers_autoprobe) {
            error = driver_attach(drv);
            if (error)
                goto out_unregister;
        }
        module_add_driver(drv->owner, drv);

        error = driver_create_file(drv, &driver_attr_uevent);
        if (error) {
            printk(KERN_ERR "%s: uevent attr (%s) failed\n",
                __func__, drv->name);
        }
        error = driver_add_groups(drv, bus->drv_groups);
        if (error) {
            /* How the hell do we get out of this pickle? Give up */
            printk(KERN_ERR "%s: driver_create_groups(%s) failed\n",
               __func__, drv->name);
        }

        if (!drv->suppress_bind_attrs) {
            error = add_bind_files(drv);
            if (error) {
                /* Ditto */
                printk(KERN_ERR "%s: add_bind_files(%s) failed\n",
                    __func__, drv->name);
            }
        }

        return 0;

    out_unregister:
        kobject_put(&priv->kobj);
        /* drv->p is freed in driver_release()  */
        drv->p = NULL;
    out_put_bus:
        bus_put(bus);
        return error;
    }
    ```
    </p>
    </details>
</p></details>