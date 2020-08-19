## Bus and driver register
This section will introduce the process of driver register to corresponding bus.
 
## important structure

<details><summary>device_driver : driver structure</summary>
<p>

```c
struct device_driver {
        const char              *name;
        struct bus_type         *bus;

        struct module           *owner;
        const char              *mod_name;      /* used for built-in modules */

        bool suppress_bind_attrs;       /* disables bind/unbind via sysfs */
        enum probe_type probe_type;

        const struct of_device_id       *of_match_table;
        const struct acpi_device_id     *acpi_match_table;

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
};
```
</p>
* bus : corresponding device bus, kernel provide several device bus, such as sdio, ubs, pci...etc  
</details>

### Process
* For register driver, the first thing we should assign the member `bus` of driver structure depend on type of device. 
    ```c
    int register_driver(struct device_driver *drv) {
        if (!drv) {
            printk("invalid parameter\n");
            return -1;
        }
        drv->bus = &${bus_type};
        driver_register(&drv->drv);
    }
    ```

sure kernel provide the function to register different driver like `sdio_register_driver`, `usb_register_driver`...etc
* After calling `driver_register()`, 