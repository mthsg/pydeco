# Changelog

## Unreleased

- `parental_owner_bonus_add` (0x4274) confirmed from an app "Adjust" capture: one write
  with `{"owner_id": str, "time": int, "bypass_time": int}` got `{"error_code": 0}`.
  `time` is the bonus in minutes (2 h in the capture: 120); `bypass_time` was 0 and its
  role is unknown. Whether `time` adds to or replaces an existing bonus was not tested.
  Right after the write, the profile's `bed_time` and `time_limits` flags read back
  unchanged. `parental_owner_bonus_add` moves out of the inferred list.
- Breaking: removed 11 unconfirmed write names (`confirmed: False`) from `WRITE`, so
  callers using them now fail. Removed for the router-rejected write: `ai_upload_state_set`
  (0x4426, the router answered `{"error_code": 1, "msg": "finalize"}`). Removed for
  features behind the upgrade paywall or without a UI path: `parental_ignore_owner_request`
  (0x4277), `family_time_set` (0x4279), `family_whitelist_add` and `family_whitelist_remove`
  (0x427A/0x427B), `dpi_app_limit_add`, `dpi_app_limit_modify` and `dpi_app_limit_remove`
  (0x428D/0x429D/0x429F), `qos_bandwidth_set` (0x421A), `dpi_qos_info_set` (0x4379) and
  `dpi_qos_mode_item_remove` (0x437A). `operation_mode_set` (0x40A1) stays inferred and the
  `READ` entries (including `family_time`, `qos_bandwidth`, `dpi_qos`) are unchanged.
  `DecoClient.raw(opcode, params)` still accepts the codes.
- Three more opcodes seen in the same bonus-time capture; the names below are inferred
  from the response fields and the app's opcode strings. Reads:
  `wired_quick_mesh_config` (0x40AB, result `{"enable": true, "support_device_list":
  [mesh unit ids]}`) and `vpn_client_server_list` (0x4372, result `{"max_count": 6,
  "server_list": []}`) are added and listed in `LIVE_CONFIRMED_READ`.
- Parental-controls capture: `parental_owner_add` (0x4271), `parental_owner_remove`
  (0x4272) and `parental_owner_modify` (0x4273) confirmed. 0x4271 sends the full profile
  payload (base64 name, schedules, filters, client_list) and returns the new owner_id;
  0x4272 takes `{"owner_list": [owner_id]}`; 0x4273 takes `owner_id` plus only the fields
  to change, including partial nested objects (observed `internet_blocked` and `bed_time`
  toggles, error_code 0). Added read `parental_insight` (0x4276, the app's parental
  usage-insight request, `HOMECARE_INSIGHT_GET`; params `date`, `owner_id`,
  `service_state`). A second 0x4274 capture sent `time: 30` twice; the 0x4270 reads
  before and after the second write differed only in `client_list` order, and whether
  `time` adds to or replaces the existing grant is not yet observable from 0x4270.
- Security and network capture: `client_list_block` (0x4017), `blocked_list_unblock`
  (0x4019), `reservation_remove` (0x40C3), port forwarding add/modify/delete
  (0x40B1-0x40B3), `fixed_wan_port_set` (0x4243), `access_control_mode_set` (0x4402),
  allow-list add/remove (0x4404/0x4405) and `mac_clone_set` (0x4227) confirmed.
  Parameter shapes changed to the observed ones: `reservation_remove` takes
  `reservation_list` (the old `mac` param is removed), `camera_security_set` drops
  `home_mode`, and `fixed_wan_port_set` keeps only `type` and `fixed_wan_port`.
  `access_control_apply_list_set` (0x4407, observed only with `enable: false` rejecting
  a request) and `camera_security_set` (0x43BF, observed only for Local Only mode) stay
  `confirmed: False`. Added read `antivirus_whitelist` (0x437B, observed `white_list`
  with iot_protection, intrusion_prevention, web_protection).

## 0.2.0

Opcode names and codes corrected after cross-checking the app's opcode table and a new
read-only live session (25/10). Read this before upgrading: several registry names changed
meaning.

### Breaking changes

- `client_list`: 0x4018 → 0x4012. 0x4018 is in fact `blocked_list` (blocked client list).
  `DecoClient.get_clients()` follows: it now reads 0x4012 and returns the real client list.
- `port_forwarding`: 0x4242 → 0x40B0. 0x4242 is `fixed_wan_port` (fixed WAN port selection),
  not port forwarding.
- Removed names: `acl`, `network_access`, `blocked_clients`, `parental_pause` (superseded by
  the entries above and by `access_control_*` / `family_time`).

### Renames (same codes, honest names)

- `vpn_server` (0x43E0) → `internet_backup`: this domain is the Internet backup access
  (enable, client_access, hotspot_list, speed_limit). The write was confirmed in capture;
  only the name was wrong.
- `vpn_server_set` (0x43E1) → `internet_backup_set`.
- `remote_management` (0x4370) → `vpn_client_info` (the app's table says VPN_CLIENT_INFO_GET).

### Corrections

- `operation_mode_set`: 0x40A2 → 0x40A1 (0x40A2 is OPERATION_MODE_BACKUP_SET).
- `camera_security_set`: 0x43BF.

### Newly confirmed writes

Observed in live captures, params documented in `pydeco.opcodes.WRITE`:
0x4038 `account_modify`, 0x4204 `env_var_sync`, 0x4209 `ieee_802_11r_set`,
0x4263 `avira_scan_start`, 0x4264 `avira_scan_stop`, 0x437E `data_analysis_set`.

### Live-confirmed reads and push

- 66 of the 73 read domains were confirmed live during the read-only emulator session of
  25/10 (0 CRC errors); the codes are listed in `LIVE_CONFIRMED_READ`.
- New push 0x4015 `client_notify`: per-client event (join/leave/change) sent by the Deco on
  its own, not requestable.

## 0.1.0

Initial release.
