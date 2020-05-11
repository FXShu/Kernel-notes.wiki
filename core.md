## core.h
#### Overview
* path : linux/net/wireless
* file : `core.c`, `core.h`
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

* cfg80211_ops : this struct is registered by `fullMAC` wireless device and/or wireless stacks, in order to handle configuration requests on their interface.<br>
For `Software` device, `cfg80211_ops` assign by `mac80211` framework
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