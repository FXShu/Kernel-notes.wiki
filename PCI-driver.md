## PCI Driver

### Important structure
<details><summary>pci_driver</summary>
<p>

```c
// describe pci device, each pci driver must create a `pci_drvier` instance.
struct pci_driver {
    struct list_head node;
    /* unique driver name */
    const char *name;
    /* pci device configure information array */
    const struct pci_device_id *id_table;
    /* callback function when install kernel module */
    int (*probe) (struct pci_dev *dev, const struct pci_device_id *id);
    /* callback function when remove kernel module */
    int (*remove) (struct pci_dev *dev);
    /* callback function when device is hang up */
    int (*suspend) (struct pci_dev *dev, pm_message_t state);
    int (*suspend_late) (struct pci_dev *dev, pm_message_t state);
    int (*resume_early) (struct pci_dev *dev);    
    /* callback function when device is resumed */
    int(*resume) (struct pci_dev *dev);
    /* callback function when device is shutdown */
    void (*shutdown) (struct pci_dev *dev);
    int (*sriov_configure) (struct pci_dev *dev, int num_vfs);
    /* exception handler */
    const struct pci_error_handlers *err_handler;
    struct device _driver driver;
    struct pci_dynids dynids;
}
```
</p></details>
<details><summary>device_driver</summary>
<p>

```c
struct device_driver {
    const char *name;
    struct bus_type *bus;
    struct module *owner;
    const char *mod_name /* used for built-in modules */
    bool suppress_bind_attrs; /* disable bind/unbind via sysfs */
    enum probe_type probe_type;
    const struct of_device_id *of_match_table;
    const struct acpi_device_id *acpi_match_table;
    int (*probe) (struct device *dev);
    int (*remove) (struct device *dev);
    int (*shutdown) (struct device *dev);
    int (*suspend) (struct device *dev, pm_message_t state);
    int (*resume) (struct device *dev);
    const struct attribute_group **groups;
    const struct dev_pm_ops *pm;
    struct driver_private *p;
}
```
</p></details>

* The time to trigger `probe`
    * register device to kernel (`device_register`, `device_add`, `device_create_vargs`, `device_create`)
    * register driver to kernel (`driver_register`)
    * looking specified `device_driver`(name) in the same bus by manual, if device is existed, execute `probe` (device_attach)
    * looking specified `driver` (name) in the same bus by manual, if driver is existed, execute `probe` (driver_attach)
    *  bind driver to specified device (device_bind_driver)

### Source Code Analysis
<details><summary>pci_register_driver</summary>
<p>

```c
#define pci_register_driver(driver) __pci_register_driver(driver, THIS_MODULE, KBUILD_MODNAME)
```
```c
int __pci_register_driver(struct pci_driver *drv, struct module *owner, const char *mod_name) {
    int error;
    
    /* initialize common driver fields */
    drv->driver.name = drv->name;
    drv->driver.bus = &pci_bus_type;
    drv->driver.owner = owner;
    drv->driver.mod_name = mod_name;
    spin_lock_init(&drv->dynids.lock);
    INIT_LIST_HEAD(&drv->dynids.list);

    /* register with core */
    error = driver_register(&drv->driver);
}
```
* copy driver information to `device_driver driver` (register device to kernel is used `device_driver`)
```c
int driver_register(struct device_driver *drv) {
    int ret;
    struct device_driver *other;
    
    BUG_ON(!drv->bus->p);
    
    if ((drv->bus->probe && drv->probe) || (drv->bus->remove && drv->remove) || (drv->bus->shutdown && drv->shutdown))
        printk(KERN_WARNING, "Driver '%s' meeds updating - please use bus_type methods\n", drv->name);
    other = driver_find(drv->name, drv->bus);
    if (other) {
        put_driver(other);
        printk(KERN_ERR, "Error : Driver '%s' is already registered, aborting...\n", drv->name);
        return -EBUSY;
    }
    ret = bus_add_register(drv);
    if (ret)
        return ret;
    ret = driver_add_groups(drv, drv->droups);
    if (ret) {
        bus_remove_driver(drv);
        return ret;
    }
    kobject_uevent(&drv->p->kobj, KOBJ_ADD);
    return ret;
}
```
* 
</p></details>