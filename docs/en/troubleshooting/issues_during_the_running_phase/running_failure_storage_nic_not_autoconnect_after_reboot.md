# Storage NIC Not Auto-Connected After Node Restart Causing iSCSI Sessions and Shared LUNs Not to Recover

## 1. Symptom

In a multi-node oGRAC environment, after a normal restart of a single node, the following may occur:

1. The storage NIC is physically UP, but the storage IP is not automatically configured.
2. Ping to the iSCSI target fails with 100% packet loss.
3. `iscsiadm -m session` shows no active sessions.
4. `lsblk` does not show the shared LUNs.
5. CMS reports `initialize gcc disk lock failed`; DSS/DB on the affected node fail to start and are OFFLINE.

## 2. Issue Locating

1. List NICs and NetworkManager connections to obtain candidate NIC names and connection names:

```bash
ip -br link
ip -br addr
nmcli dev status
nmcli con show
```

2. Check whether the storage NIC is set to auto-connect at boot and whether the storage IP is configured:

```bash
grep -H -E 'ONBOOT|IPADDR|PREFIX|DEVICE|BOOTPROTO' /etc/sysconfig/network-scripts/ifcfg-<storage_nic>
nmcli -f connection.autoconnect,ipv4.addresses con show "<storage_connection>"
```

If `ONBOOT=no` or `connection.autoconnect: no` and the storage NIC has no storage IP, the storage NIC will not automatically connect after node restart.

3. Check the storage link after restart:

```bash
ip -br addr show <storage_nic>
ping -c 3 <iSCSI_target_IP>
iscsiadm -m session
lsblk -o NAME,SIZE,TYPE,MODEL,WWN
```

4. Check CMS/DSS/DB status as the oGRAC runtime user:

```bash
cms stat -res dss
cms stat -res db
```

In the failure case, `iscsiadm -m session` shows no active sessions, ping to the iSCSI target has 100% packet loss, and the CMS log reports `initialize gcc disk lock failed`.

## 3. Root Cause

The storage NIC is configured with `ONBOOT=no`, and the NetworkManager connection is configured with `connection.autoconnect: no`. After node restart, the storage NIC is not automatically connected and the storage IP is not configured.

```text
Storage NIC has no IP
¡ú iSCSI target is unreachable
¡ú No active iSCSI sessions
¡ú Shared LUNs are not visible
¡ú CMS fails to initialize the shared disk lock
¡ú DSS/DB fail to start
```

## 4. Solution

**1. Temporary Recovery**

If the storage NIC has not automatically configured the storage IP, execute the following in order:

```bash
ip addr add <storage_IP>/<prefix_length> dev <storage_nic>
ping -c 3 <iSCSI_target_IP>
iscsiadm -m node --login
iscsiadm -m session
rescan-scsi-bus.sh
lsblk -o NAME,SIZE,TYPE,MODEL,WWN
```

After confirming that the shared LUNs, WWNs, symlinks, and permissions are visible, wait for CMS to automatically start DSS/DB. Do not directly restart database processes. `ip addr add` is a temporary configuration and will be lost after restart. Temporary recovery is only for on-site recovery of the current failed node; after recovery, permanent fix must still be applied to all nodes.

**2. Permanent Fix**

Configure the storage NIC to auto-connect at boot and set a static storage IP:

```bash
nmcli connection modify "<storage_connection>" \
  connection.autoconnect yes \
  ipv4.method manual \
  ipv4.addresses <storage_IP>/<prefix_length>
```

Verify the configuration:

```bash
nmcli -f connection.autoconnect,ipv4.addresses con show "<storage_connection>"
grep -E 'ONBOOT|IPADDR|PREFIX|BOOTPROTO' /etc/sysconfig/network-scripts/ifcfg-<storage_nic>
```

Expected result: `connection.autoconnect: yes` and `ONBOOT=yes`.

All nodes in the oGRAC cluster that are configured with an independent storage network and iSCSI shared LUNs must confirm that the storage NIC has `ONBOOT=yes` or `connection.autoconnect=yes` and uses its own static storage IP. Each node must verify its actual storage NIC name, connection name, and storage IP; do not configure only the failed node.