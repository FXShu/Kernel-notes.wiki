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
`dev_add_pack` register packet (Ethertype : ETH_P_802_2) handle. <br>
ieee70211_rx_h_data -> ieee80211_deliver_skb -> netif_receive_skb ->netif_receive_skb_internal -> __netif_receive_skb -> __netif_receive_skb_core <br>
```c
__netif_receive_skb_core {
        .
        .
        .
    type = skb->protocol;
    if (likely(!delver_exact)) {
        deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type, &ptype_base[ntohs(type) & PTYPE_HASH_MASK])
    }
}
```
deliver_ptype_list_skb {
    list_for_each_entry_rcu(ptype, ptype_list, list) {
        if (ptype->ptype != type)
            continue;
        if (pt_prev)
            deliver_skb(skb, pt_prev, orig_dev);
        pt_prev = ptype;
    }
    *pt = pt_prev;
}

static inline int deliver_skb() {
    if (unlikely(skb_orphan_frags(skb, GFP_ATOMIC)))
        return -ENOMEM;
    atomic_inc(&skb->users);
    return pt_prev->func(skb, skb->dev, pt_prev, orig_dev);
}
### Agent between upper protocol and MAC sub-layer
Consider of network scalability, LLC provide `Service Access Pointer(SAP)` to upper protocol.<br>
LLC will notify the registered service when receive the message from the corresponding SAP.
