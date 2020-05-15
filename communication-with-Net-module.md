## Communication with Net kernel module
### Overview
* Net module uses `Generic Netlink` communicate with user space.

### Mechanism
### Process
* Init
```c
static int __init genl_init(void) {
    int err;
    err = genl_register_family(&genl_ctrl);
    if (err < 0)
        goto problem;
    err = register_pernet_subsys(&genl_pernet_ops);
    if (err)
        goto problem;
    return 0;
problem :
    panic("GENL: Cannot register controller: %d\n", err);
}
```
```c
static struct pernet_operations genl_pernet_ops = {
    .init = genl_pernet_init;
    .exit = genl_pernet_exit;
}
```
```c
static int __net_init genl_pernet_init(struct net *net) {
    struct netlink_kernel_cfg cfg = {
        .input = genl_rcv,
        .flags = NL_CFG_F_NOROOT_RECV,
        .bind = genl_bind,
        .unbind = genl_unbind,
    };
    net->genl_sock = netlink_jernel_create(net, NETLINK_GENERIC, &cfg)
    if (!net->genl_sock && net_eq(net, &init_net))
        panic("GENL: Cannot initialize generic netlink\n");
    if (!net->genl_sock)
        return -ENOMEM;
    return 0;
}
```
```c
static void genl_rcv(struct sk_buff *skb) {
    down_read(&cb_lock);
    netlink_rev_skb(skb, &genl_recv_msg);
    up_read(&cb_lock);
}
```
```c
static int genl_rcv_msg(struct sk_buff *skb, struct nlmsghdr *nlh, struct netlonk_ext_ack *extack) {
    const struct genl_family *family;
    int err;
    family = genl_family_find_byid(nlh->nlmsg_type);
    if (family == NULL) 
        return -ENOENT;
    if (!family->parallel_ops)
        genl_lock();
    err = genl_family_rcv_msg(family, skb, nlh, extack);
    if (!family->parallel_ops)
        genl_unlock();
    return err;
}
```
```c
static int genl_family_rcv_msg(const struct genl_family *family, struct sk_buff *skb, struct nlmsghdr *nlh, struct netlink_ext_ack *extack) {
    const struct genl_ops *ops;
    struct net *net = sock_net(skb->sk);
    struct genlmsghdr *hdr = nlmsg_data(nlh);
    int hdrlen;

    /* this family doesn't exist in this netns */
    if (!family->netsock && net_eq(net, &init_net))
        return -ENOENT;
    hdrlen = GENL_HDRLEN + family->hdrsize;
    if (nlh->nlmsg_len < nlmsg_msg_size(hdrlen))
        return -EINVAL;
    ops = genl_get_cmd(hdr->cmd, family);
    if (ops == NULL)
        return -EOPNETSUPP;
    if ((ops->flags & GENL_ADMIN_PERM) && !netlink_capable(skb, CAP_NET_ADMIN))
        return -EPERM;
    if ((ops->flags & GENL_UNS_ADMIN_PERM) && !netlink_ns_capable(skb, net->user_ns, CAP_NET_ADMIN))
        return -EPREM;
    
}
```