## net_device

#### Overview
`net_device` is used to describe network device in linux

#### Define
define at linux/include/linux/netdevice.h

#### Structure
```c
struct net_device {
    char name[IFNAMSIZ];
    struct hlist_mode name_hlist;
    char *ifalias;
    /* I/O specific fields */
    unsigned long mem_end; /* shared memory end */
    unsigned long mem_start; /* shared memory start */
    unsigned long base_addr; /* device I/O address */
    unsigned int irq; /* device IRQ number */
     
}
```