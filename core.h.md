### core.h
#### Overview
* path : linux/net/wireless
* Import structure : 
```c
cfg80211_registered_device {
    const struct cfg80211_ops *ops;
    struct list_head list;

    /* rfkill support */
    struct rfkill_ops rfkill_ops;
    struct rfkill *rfkill;
    struct work_struct rfkill_block;
    
    char country_ie_alpha2;
    const struct ieee80211_regdomain *requested_regd;
    
    enum environment_cap env;
    /* wiphy index, internal only */
    int wiphy;
    /* protected by RTNL */
    int devlist_generation, wdev_id;
    int opencount;
    wait_queue_head_t dev_wait;

    struct list_head beacon_registerations;
    spinlock_t beacon_registerations_lock;
    
    struct list_head mlme_unreg;
    spinlock_t mlme_unreg_lock;
    struct work_struct mlme_unreg_wk;

    /* protected by RTNL only */
    int num_running_ifaces;
    int num_running_monitor_ifaces;
    u64 cookie_counter;

    /* BSSes/scanning */
    spinlock_t bss_lock;
    struct list_head bss_list;
    struct rb_root bss_tree;
    u32 bss_generation;
    u32 bss_entries;
    struct cfg80211_scan_request *scan_req; /* protectde by RTNL */
    struct sk_buff *scan_msg;
    struct list_head sched_scan_req_list;
    time64_t suspend_at;
    struct work_struct scan_done_wk;

    struct genl_info *cur_cmd_info;
    
    struct work_struct conn_work;
    struct work_struct event_work;

    struct delayed_work dfs_update_channels_wk;

    /* netlink port which start critical protocol (0 means not started) */
    u32 crit_proto_nlportid;

    struct cfg80211_coalesce *coalesce;
    
    struct work_struct destroy_work;
    struct work_struct sched_scan_stop_wk;
    struct work_struct sched_scan_res_wk;

    struct cfg80211_chan_def radar_chandef;
    struct work_struct propagate_radar_detect_wk;

    struct cfg80211_chan_def cac_done_chandef;
    struct work_struct propagate_cac_done_wk;
   
    struct wiphy wiphy __aligned(NETDEV_ALIGN);
}
```

* cfg80211_ops : this struct is registered by `fullMAC` wireless device and/or wireless stacks, in order to handle configuration requests on their interface.

