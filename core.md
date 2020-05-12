## core
#### Overview
* path : linux/net/wireless
* file : `core.c`, `core.h`
* Import structure : 
* `cfg80211_registered_device` : this structure define parameter and behavior of wireless device, core provide a lot of function can set/get this structure.
    <details>
    <summary>cfg80211_registered_device</summary>
    <p>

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
    </p>
    </details>

* cfg80211_ops : this struct is registered by `fullMAC` wireless device and/or wireless stacks, in order to handle configuration requests on their interface.<br>
For `Software` device, `cfg80211_ops` assign by `mac80211` framework
    <details>
    <summary>mac80211_config_ops</summary>
    <p>

    ```c
    Define at linux/net/mac80211/cfg.c
    const struct cfg80211_ops mac80211_config_ops = {
      .add_virtual_intf = ieee80211_add_iface,
      .del_virtual_intf = ieee80211_del_iface,
      .change_virtual_intf = ieee80211_change_iface,
      .start_p2p_device = ieee80211_start_p2p_device,
      .stop_p2p_device = ieee80211_stop_p2p_device,
      .add_key = ieee80211_add_key,
      .del_key = ieee80211_del_key,
      .get_key = ieee80211_get_key,
      .set_default_key = ieee80211_config_default_key,
      .set_default_mgmt_key = ieee80211_config_default_mgmt_key,
      .set_default_beacon_key = ieee80211_config_default_beacon_key,
      .start_ap = ieee80211_start_ap,
      .change_beacon = ieee80211_change_beacon,
      .stop_ap = ieee80211_stop_ap,
      .add_station = ieee80211_add_station,
      .del_station = ieee80211_del_station,
      .change_station = ieee80211_change_station,
      .get_station = ieee80211_get_station,
      .dump_station = ieee80211_dump_station,
      .dump_survey = ieee80211_dump_survey,
    #ifdef CONFIG_MAC80211_MESH
      .add_mpath = ieee80211_add_mpath,
      .del_mpath = ieee80211_del_mpath,
      .change_mpath = ieee80211_change_mpath,
      .get_mpath = ieee80211_get_mpath,
      .dump_mpath = ieee80211_dump_mpath,
      .get_mpp = ieee80211_get_mpp,
      .dump_mpp = ieee80211_dump_mpp,
      .update_mesh_config = ieee80211_update_mesh_config,
      .get_mesh_config = ieee80211_get_mesh_config,
      .join_mesh = ieee80211_join_mesh,
      .leave_mesh = ieee80211_leave_mesh,
    #endif
      .join_ocb = ieee80211_join_ocb,
      .leave_ocb = ieee80211_leave_ocb,
      .change_bss = ieee80211_change_bss,
      .set_txq_params = ieee80211_set_txq_params,
      .set_monitor_channel = ieee80211_set_monitor_channel,
      .suspend = ieee80211_suspend,
      .resume = ieee80211_resume,
      .scan = ieee80211_scan,
      .abort_scan = ieee80211_abort_scan,
      .sched_scan_start = ieee80211_sched_scan_start,
      .sched_scan_stop = ieee80211_sched_scan_stop,
      .auth = ieee80211_auth,
      .assoc = ieee80211_assoc,
      .deauth = ieee80211_deauth,
      .disassoc = ieee80211_disassoc,
      .join_ibss = ieee80211_join_ibss,
      .leave_ibss = ieee80211_leave_ibss,
      .set_mcast_rate = ieee80211_set_mcast_rate,
      .set_wiphy_params = ieee80211_set_wiphy_params,
      .set_tx_power = ieee80211_set_tx_power,
      .get_tx_power = ieee80211_get_tx_power,
      .set_wds_peer = ieee80211_set_wds_peer,
      .rfkill_poll = ieee80211_rfkill_poll,
      CFG80211_TESTMODE_CMD(ieee80211_testmode_cmd)
      CFG80211_TESTMODE_DUMP(ieee80211_testmode_dump)
      .set_power_mgmt = ieee80211_set_power_mgmt,
      .set_bitrate_mask = ieee80211_set_bitrate_mask,
      .remain_on_channel = ieee80211_remain_on_channel,
      .cancel_remain_on_channel = ieee80211_cancel_remain_on_channel,
      .mgmt_tx = ieee80211_mgmt_tx,
      .mgmt_tx_cancel_wait = ieee80211_mgmt_tx_cancel_wait,
      .set_cqm_rssi_config = ieee80211_set_cqm_rssi_config,
      .set_cqm_rssi_range_config = ieee80211_set_cqm_rssi_range_config,
      .mgmt_frame_register = ieee80211_mgmt_frame_register,
      .set_antenna = ieee80211_set_antenna,
      .get_antenna = ieee80211_get_antenna,
      .set_rekey_data = ieee80211_set_rekey_data,
      .tdls_oper = ieee80211_tdls_oper,
      .tdls_mgmt = ieee80211_tdls_mgmt,
      .tdls_channel_switch = ieee80211_tdls_channel_switch,
      .tdls_cancel_channel_switch = ieee80211_tdls_cancel_channel_switch,
      .probe_client = ieee80211_probe_client,
      .set_noack_map = ieee80211_set_noack_map,
    #ifdef CONFIG_PM
      .set_wakeup = ieee80211_set_wakeup,
    #endif
      .get_channel = ieee80211_cfg_get_channel,
      .start_radar_detection = ieee80211_start_radar_detection,
      .end_cac = ieee80211_end_cac,
      .channel_switch = ieee80211_channel_switch,
      .set_qos_map = ieee80211_set_qos_map,
      .set_ap_chanwidth = ieee80211_set_ap_chanwidth,
      .add_tx_ts = ieee80211_add_tx_ts,
      .del_tx_ts = ieee80211_del_tx_ts,
      .start_nan = ieee80211_start_nan,
      .stop_nan = ieee80211_stop_nan,
      .nan_change_conf = ieee80211_nan_change_conf,
      .add_nan_func = ieee80211_add_nan_func,
      .del_nan_func = ieee80211_del_nan_func,
      .set_multicast_to_unicast = ieee80211_set_multicast_to_unicast,
      .tx_control_port = ieee80211_tx_control_port,
      .get_txq_stats = ieee80211_get_txq_stats,
      .get_ftm_responder_stats = ieee80211_get_ftm_responder_stats,
      .start_pmsr = ieee80211_start_pmsr,
      .abort_pmsr = ieee80211_abort_pmsr,
      .probe_mesh_link = ieee80211_probe_mesh_link,
      .set_tid_config = ieee80211_set_tid_config,
      .reset_tid_config = ieee80211_reset_tid_config,
    };
    ```

    </p>
    </details>

#### Process(Taking _software_ device setup access pointer for example)
* Init<br>
    Register netlink callback function(Not sure who will send this command) 

```c
static const struct genl_ops hwsim_ops[] = {
    ... ,
    {
        .cmd = HWSIM_CMD_NEW_RADIO,
        .validate = GELN_DONT_VALIDATE_STRICT | GENL_DONT_VALIDDATE_DUMP,
        .doit = hwsim_new_radio_nl,
        .flags = GENL_UNS_ADMIN_PREM,
    },
    ...
}
```
<details><summary>static int hwsim_new_radio_nl(struct sk_buff *msg, struct genl_info *info)</summary>
<p>

```c
static int hwsim_new_radio_nl(struct sk_buff *msg, struct genl_info *info) {
    struct hwsim_new_radio_params param = {0};
    const char *hwname = NULL;
    int ret;

    param.reg_strict = info->attrs[HWSIM_ATTR_REG_STRICT_REG];
    param.p2p_device = info->attrs[HWSIM_ATTR_SUPPORT_P2P_DEVICE];
    param.channels = channels
    param.destory_on_close = info->attrs[HWSIM_ATTR_DESTROY_RADIO_ON_CLOSE];
    if(info->attrs[HWSIM_ATTR_CHANNELS]) {
        param.channels = nla_get_u32(info->attrs[HWSIM_ATTR_CHANNELS]);
    }
    if (param.channels < 1) {
        GENL_SET_ERR_MSG(info, "must have at least one channel");
        return -EINVAL;
    }
    if (param.channels > CFG80211_MAX_NUM_DIFFERENT_CHANNELS) {
        GENL_SET_ERR_MSG(info, "too many channels specified");
        return -EINVAL;
    }
    if (info->attr[HWSIM_ATTR_NO_VIF])
        param.no_vif = true;
    if (info->attrs[HWSIM_ATTR_USE_CHANCTX])
        param.use_chanctx = true;
    else
        param.use_chanctx = (param.channels > 1);
    if (info->attrs[HWSIM_ATTR_REG_HINT_ALPHA2])
        param.reg_alpha2 = nla_data(info->attrs[HWSIM_ATTR_REG_HINT_ALPHA2]);
    if (info->attrs[HWSIM_ATTR_REG_CUSTOM_REG]) {
        u32 idx = nla_get_u32(info->attrs[HWSIM_ATTR_REG_CUSTOM_REG]);
        if (idx > ARRAY_SIZE(hwsim_world_regdom_custom))
            return -EINVAL;
        idx = array_index_nospec(idx, ARRAY_SIZE(hwsim_world_regdom_custom));
        param.regd = hwsim_world_regdom_custom[idx];
    }
    if (info->attrs[HWSIM_ATTR_PERM_ADDR]) {
        if (!is_valid_ether_addr(nla_data(info->attrs[HWSIM_ATTR_PERM_ADDR]))) {
            GENL_SET_ERR_MSG(info, "MAC is no valid source addr");
            NL_SET_BAD_ATTR(info->extack, info->attrs[HWSIM_ATTR_PERM_ADDR])l
            return -EINVAL;
        }
        param.perm_addr = nla_data(info->attrs[HWSIM_ATTR_PERM_ADDR]);
    }
    if (info->attrs[HWSIM_ATTR_IFTYPE_SUPPORT]) {
        param.iftypes = nla_get_u32(info->attrs[HWSIM_ATTR_IFTYPE_SUPPORT]);
        if (param.iftypes & ~HWSIM_IFTYPE_SUPPORT_MASK) {
            NL_SET_ERR_ATTR(info->extack, info->attrs[HWSIM_ATTR_IFTYPE_SUPPORT], "cannot support more iftypes than kernel");
            return -EINVAL;
        }
    } else {
        param.iftypes = HWSIM_IFTYPE_SUPPORT_MASK;
    }
    /* ensure both flag and iftype support is honored */
    if (param.p2p_device || param.iftypes & BIT(NL80211_IFTYPE_P2P_DEVICE)) {
        param.iftypes |= BIT(NL80211_IFTYPE_P2P_DEVICE);
        param.p2p_device = true;
    }
    if (info->attrs[HWSIM_ATTR_CIPHER_SUPPORT]) {
        u32 len = nla_len(info->attrs[HWSIM_ATTR_CIPHER_SUPPORT]);
        param.ciphers = nla_data(info->attrs[HWSIM_ATTR_CIPHER_SUPPORT]);
        if (len % sizeof(u32)) {
            NL_SET_ERR_MSG_ATTR(info->extack, info->attrs[HWSIM_ATTR_CIPHER_SUPPORT], "bad cipher list length");
            return -EINVAL;
        }
        param.n_ciphers = len / sizeof(u32);
        if (param.n_ciphers > ARRAY_SIZE(hwsim_ciphers)) {
            NL_SET_ERR_ATTR(info->extack, info->attrs[HWSIM_ATTR_CIPHER_SUPPORT], "too many ciphers specified");
            return -EINVAL;
        }
        if (!hwsim_known_ciphers(param.ciphers, param.n_ciphers)) {
            NL_SET_ERR_MSG_ATTR(info->extack, info->attrs[HWSIM_ATTR_CIPHER_SUPPORT], "unsupported ciphers specified");
            return -EINVAL;
        }
    }
    if (info->attrs[HWSIM_ATTR_RADIO_NAME]) {
        hwname = kasprintf(GFP_KERNEL, "%.*s", nla_len(info->attrs[HWSIM_ATTR_RADIO_NAME]), (char*)nla_data(info->attrs[HWSIM_ATTR_RADIO_NAME]));
        if (!hwname)
            return -ENOMEM;
        param.hwname = hwname;
    }
    ret = mac80211_hwsim_new_readio(info, &param);
    kfree(hwname);
    return ret;
}
```

</p>
</details>

```c
struct hwsim_new_radio_params {
    unsigned int channels;
    const char *reg_alpha2;
    const struct ieee80211_regdomain *regd;
    bool reg_strict;
    bool p2p_device;
    bool use_chanctx;
    bool destroy_on_close;
    const char *hwname;
    bool no_vif;
    const u8 *perm_addr;
    u32 iftypes;
    u32 *ciphers;
    u8 n_ciphers
}
```
* perm_addr : wireless device MAC address.