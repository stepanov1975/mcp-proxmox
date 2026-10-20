# Hermes: guest power and backup-creation allowlist

Hermes supports per-server `mcp_servers.proxmox.tools.include`. No server code patch is needed to expose a limited write surface. Use an **exact-name allowlist**, not `proxmox_*` or a denylist: future tools then remain unavailable by default.

The server itself must run with `PROXMOX_ALLOW_ELEVATED=true` to advertise and execute the requested write tools. Set the Hermes allowlist **before** enabling that flag. Keep TLS verification and the existing trusted CA enabled; do not broaden Proxmox token privileges beyond the requested guest operations.

## Allowed surface

Preserve these 20 existing read tools:

```text
proxmox_get_nodes
proxmox_get_node_status
proxmox_get_vms
proxmox_get_vm_status
proxmox_get_storage
proxmox_get_cluster_status
proxmox_list_templates
proxmox_get_next_vmid
proxmox_generate_terraform
proxmox_list_snapshots_vm
proxmox_list_snapshots_lxc
proxmox_list_backups
proxmox_get_task_status
proxmox_get_vm_config
proxmox_whoami
proxmox_get_guest_ips
proxmox_get_rrd_data
proxmox_get_pools
proxmox_get_ha_resources
proxmox_get_firewall_rules
```

Add only these eight tools:

```text
proxmox_start_vm
proxmox_start_lxc
proxmox_shutdown_vm
proxmox_shutdown_lxc
proxmox_stop_vm
proxmox_stop_lxc
proxmox_create_backup_vm
proxmox_create_backup_lxc
```

Set the combined list using `hermes config set mcp_servers.proxmox.tools.include '<JSON array of the exact names above>'`. Preserve existing resource/prompt utilities and disabled sampling. Do not add reboot, restore, deletion, snapshot creation, guest creation/configuration, migration, command execution, or physical-node power operations. `shutdown` is graceful; `stop` is forced. Backup creation is a real Proxmox task, not just a local metadata change.

## Boundary and verification

This is **Hermes exposure control**, not a server-side per-tool authorization layer. With elevated mode enabled, direct MCP clients can discover all 67 native tools. Proxmox ACLs remain an independent authorization layer; direct access under the same OS account is not isolated. In particular, `VM.Backup` is not a promise that backup deletion is independently forbidden by Proxmox. Keep `proxmox_delete_backup` excluded in Hermes. If server-level rejection of all other writes is required, client filtering alone is insufficient.

Verify in a separate short-lived Hermes-runtime process using only the Proxmox server configuration:

1. Connect the configured launcher through native MCP discovery and compare registered native tools to the exact 28-name set. Four existing resource/prompt utility wrappers are additional read-only helpers.
2. Enumerate the raw server tool list and confirm every excluded tool is absent from the Hermes registry. Dispatch excluded names with empty arguments and require `Unknown tool` before any RPC. Do not call excluded names directly against the elevated MCP server.
3. Exercise real reads such as nodes, `whoami`, and backup listing. Do not invoke permitted power/backup tools merely to test their exposure.
4. Close only the verifier's own subprocess. Do not stop the gateway or shared MCP connections.

Verified on 2026-10-20 against the unchanged installed source tree at `27a63ade7a8bafa8bfd785281c41a7d4d4114f24` (same reviewed source tree as `a4d11ca5e95f551047a9c6a0b26708aa6ddc5fa9`): 28 native tools plus four utility wrappers registered; all 39 other native tools rejected by the Hermes dispatcher; real nodes, permissions, and backup-list reads succeeded; zero guest-power or backup-creation operations executed. Private host evidence is `/home/alex/.local/share/mcp-proxmox/guest-backup-policy-verification.json`.

## Activation and rollback

Running MCP processes retain their old launcher environment and registered tools. Current Hermes documentation supports `/reload-mcp`; arrange that reload explicitly with the user, or use a fresh independent Hermes process. Changing configuration alone does not establish activation in an already-running gateway. Do not restart the gateway or kill its MCP child merely to activate this policy.

Rollback: set the launcher to `PROXMOX_ALLOW_ELEVATED=false`, restore a read-only `tools.include` list through `hermes config set`, and arrange a controlled reload. Leave credentials, CA, and Proxmox ACLs alone unless separately authorized.
