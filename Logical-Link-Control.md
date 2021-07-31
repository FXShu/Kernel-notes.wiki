## Logical Link Control
Logical Link Control(LLC) is a sub-layer of Layer2. LLC provides a abstract interface for upper protocol to interaction with physical network.
LLC sub-layer provide several service
* Connection between Upper protocol and MAC sub-layer.
* Data flow control.

### LLC sub-layer initialize process

```c
static struct packet_type llc_packet_type __read_mostly = {
    .type = cpu_to_be16(ETH_P_802_2),
    .func = llc_rcv,  
};
static struct packet_type llc_tr_packet_type __read_mostly = {
    .type = cpu_to_be16(ETH_P_TR_802_2),
    .func = llc_rcv,
}

static int __init llc_init(void) {
    dev_add_pack(&llc_packet_type);
    dev_add_pack(&llc_tr_packet_type);
}
module_init(llc_init);
```
<details><summary>dev_add_pack() : register packet (Ethertype : ETH_P_802_2) handler.</summary>
<p>

```c
void dev_add_pack(struct packet_type *pt) {
    struct list_head *head = ptype_head(pt);
    spin_lock(&ptype_lock);
    list_add_rcu(&pt->list, head);
    spin_unlock(&ptype_lock);
}
```
```c
static inline struct list_head *ptype_head(const struct packet_type *pt) {
    if (pt->type == htons(ETH_P_ALL))
        return pt->dev ? &pt->dev->ptype_all : &ptype_all;
    else
        return pt->dev ? &pt->dev->ptype_specific : & ptype_base[ntohs(pt->type) & PTYPE_HASH_MASK];
}
```
</p>

</details>

`ieee70211_rx_h_data` -> `ieee80211_deliver_skb` -> `netif_receive_skb` -> `netif_receive_skb_internal` -> `__netif_receive_skb` -> `__netif_receive_skb_core` <br>
<details><summary>__netif_receive_skb_core</summary>
<p>

```c
static int __netif_receive_skb_core(struct sk_buff **pskb, bool pfmemalloc, struct packet_type **ppt_prev) {
        .
        .
        .
    type = skb->protocol;
    if (likely(!delver_exact)) {
        deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type, &ptype_base[ntohs(type) & PTYPE_HASH_MASK])
    }
}
```
</p>
</details>
<details><summary>deliver_ptype_list_skb</summary>
<p>

```c
static inline void deliver_ptype_list_skb(struct sk_buff *skb, struct packet_type **pt, struct net_device *orig_dev, __be16 type, struct list_head *ptype_list) {
    list_for_each_entry_rcu(ptype, ptype_list, list) {
        if (ptype->ptype != type)
            continue;
        if (pt_prev)
            deliver_skb(skb, pt_prev, orig_dev);
        pt_prev = ptype;
    }
    *pt = pt_prev;
}
```
</p>
</details>
<details><summary>deliver_skb</summary>
<p>

```c
static inline int deliver_skb(struct sk_buff *skb, struct packet_type *pt_prev, struct net_device *orig_dev) {
    if (unlikely(skb_orphan_frags(skb, GFP_ATOMIC)))
        return -ENOMEM;
    atomic_inc(&skb->users);
    return pt_prev->func(skb, skb->dev, pt_prev, orig_dev);
}
```
</p>
</details>

### Agent between upper protocol and MAC sub-layer
Consider of network scalability, LLC provide `Service Access Pointer(SAP)` to upper protocol.<br>
LLC will notify the registered service when receive the message from the corresponding SAP. <br>

First let's trace how the `SAP` generate : <br>
<details><summary>llc_sap_open</summary>
<p>

```c
struct llc_sap *llc_sap_open(unsigned char lsap, int (*func)(struct sk_buff *skb, 
     struct net_device *dev, struct packet_type *pt, struct net_device *orig_dev)) {
    struct llc_sap *sap = NULL;

    spin_lock_bh(&llc_sap_list_lock);
    if (__llc_sap_find(lsap))
        goto out;
    sap = llc_sap_alloc();
    if (!sap)
        goto out;
    sap->laddr.lsap = lsap;
    sap->rcv_func = func;
    list_add_tail_rcu(&sap->node, &llc_sap_list);  //llc_sap_list is static link list at llc module to storage SAP member
out:
    spin_unlock_bh(&llc_sap_list_lock);
    return sap;
}
```
</p>
</details>
<blockquote>
Several service registered at linux-5.4.105 <br>
<details><summary>SNAP (Subnetwork Access Protocol)</summary>
<p>

```c
static int __init snap_init(void) {
    snap_sap = llc_sap_open(0xAA, snap_rcv);
    if (!snap_sap) {
        printk(snap_err_msg);
        return -EBUSY;
    }
    return 0;
}
```
</p>
</details>
<details><summary>STP (Spanning Tree Protocol)</summary>
<p>

```c
int stp_proto_register(const struct stp_proto *proto)
{
    int err = 0;

    mutex_lock(&stp_proto_mutex);
    if (sap_registered++ == 0) {
        sap = llc_sap_open(LLC_SAP_BSPAN, stp_pdu_rcv); // #define LLC_SAP_BSPAN 0x42
        if (!sap) {
            err = -ENOMEM;
            goto out;
        }
    }
    if (is_zero_ether_addr(proto->group_address))
        rcu_assign_pointer(stp_proto, proto);
    else
        rcu_assign_pointer(garp_protos[proto->group_address[5] -
                           GARP_ADDR_MIN], proto);
out:
    mutex_unlock(&stp_proto_mutex);
    return err;
}
```
</p>
</details>
</blockquote>

<details><summary>llc_rcv</summary>
<p>

```c
int llc_rcv(struct sk_buff *skb, struct net_device *dev, struct packet_type *pt, struct net_device *orig_dev) {
        .
        .
        .
    struct llc_sap *sap;
    struct llc_pdu_sn *pdu;
        .
        .
        .
    pdu = llc_pdu_sn_hdr(skb); // extract llc header from sk_buff
    if (unlikely(!pdu->dsap))
        goto headle_station;
    sap = llc_sap_find(pdu->dsap);
}
```
</p>
</details>