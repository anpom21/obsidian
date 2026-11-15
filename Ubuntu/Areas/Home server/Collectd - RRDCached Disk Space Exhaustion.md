---
created: <% tp.date.now("YYYY-MM-DD") %>
tags:
source:
aliases:
---
## 1. Problem description

An Ubuntu server with a 500 GB disk accumulated approximately **306 GB of monitoring data** in:

```
/var/lib/rrdcached/db/localhost/
```

The monitoring system consisted of:

- **Collectd:** Collects system performance metrics, including network interface statistics.
- **RRDCached:** Caches writes to Round Robin Database (RRD) files.
- **RRDtool:** Stores historical monitoring metrics in fixed-size `.rrd` files.

### Root cause

Collectd was configured to monitor all network interfaces, including temporary virtual Ethernet interfaces (`veth*`).

These interfaces are commonly created and destroyed by Docker containers and other container networking systems.

Every time Collectd encountered a new virtual interface, it created a directory containing four RRD files:

```
/var/lib/rrdcached/db/localhost/
├── interface-veth1234567/
│   ├── if_packets.rrd
│   ├── if_octets.rrd
│   ├── if_errors.rrd
│   └── if_dropped.rrd
├── interface-vethabcdef0/
│   ├── if_packets.rrd
│   ├── if_octets.rrd
│   ├── if_errors.rrd
│   └── if_dropped.rrd
└── ...
```

**The critical issue:** When these temporary network interfaces disappeared, Collectd did not automatically delete their historical RRD databases.

Consequently, the number of RRD files continued increasing even though the interfaces no longer existed.

Although individual RRD files have bounded sizes, the total number of files was effectively unbounded.

### Observed statistics

|Metric|Value|
|---|--:|
|Total disk capacity|500 GB|
|Monitoring directory size|306 GB|
|Total RRD files|1,094,773|
|Historical `veth` directories|273,695|
|Currently active `veth` interfaces|5|
|Individual RRD file size|~295 KB|
|Files per virtual interface|4|
|Approximate storage per interface|1.2 MB|

The server also reported:

```
rrdcached: cannot close journal: No space left on device
```

This indicated that disk exhaustion had started affecting the monitoring service itself.

---

## 2. Permanent fix

The solution is to configure Collectd to ignore temporary virtual Ethernet interfaces.

### Configuration file

```
/etc/collectd/collectd.conf.d/interface.conf
```

**Original configuration:**

```
LoadPlugin interface

<Plugin interface>
    IgnoreSelected false
</Plugin>
```

This configuration caused Collectd to monitor all interfaces because no interface filters were specified.

**Updated configuration:**

```
LoadPlugin interface

<Plugin interface>
    Interface "/^veth/"
    IgnoreSelected true
</Plugin>
```

### Explanation

|Setting|Purpose|
|---|---|
|`LoadPlugin interface`|Enables network interface monitoring.|
|`Interface "/^veth/"`|Matches network interfaces whose names begin with `veth`.|
|`IgnoreSelected true`|Excludes matching interfaces from monitoring.|

The `/^veth/` expression is a regular expression.

This configuration continues monitoring physical network interfaces, VPN interfaces, and other interfaces that do not match the exclusion pattern.

### Validate configuration

```
sudo collectd -t -C /etc/collectd/collectd.conf
```

A successful validation returns exit code `0`.

### Apply configuration

```
sudo systemctl restart collectd
```

**This prevents new `veth` monitoring databases from being created, but does not remove existing databases.**

---

## 3. Cleanup procedure for affected machines

If a machine has already accumulated excessive monitoring data, historical RRD files must be removed separately.

### Step 1: Identify affected directories

Count historical virtual interfaces:

```
sudo find /var/lib/rrdcached/db/localhost \
  -maxdepth 1 -type d -name 'interface-veth*' | wc -l
```

Compare against currently active interfaces:

```
ip -o link show | grep -c 'veth'
```

A large discrepancy indicates accumulated historical monitoring databases.

### Step 2: Stop monitoring services

```
sudo systemctl stop collectd
sudo systemctl stop rrdcached
```

### Step 3: Remove historical databases

**Warning:** This permanently deletes historical monitoring statistics for virtual Ethernet interfaces. Ensure this history is no longer needed.

```
sudo find /var/lib/rrdcached/db/localhost \
  -mindepth 1 -maxdepth 1 \
  -type d -name 'interface-veth*' \
  -exec rm -rf -- {} +
```

This command only removes RRD directories matching `interface-veth*`.

It does not affect Docker containers, actual network interfaces, or application data.

### Step 4: Restart monitoring

```
sudo systemctl start rrdcached
sudo systemctl start collectd
```

### Step 5: Verify

```
df -h /

sudo du -sh /var/lib/rrdcached/db/localhost

systemctl status collectd rrdcached
```

Confirm that the directory size has decreased and both services are running normally.

---

## 4. Prevention on future machines

For every new Ubuntu server using Collectd with the interface plugin, ensure the exclusion is configured **before enabling monitoring**.

The following command creates the recommended interface plugin configuration:

```
sudo tee /etc/collectd/collectd.conf.d/interface.conf > /dev/null <<'EOF'
LoadPlugin interface

<Plugin interface>
    Interface "/^veth/"
    IgnoreSelected true
</Plugin>
EOF
```

Then validate and apply:

```
sudo collectd -t -C /etc/collectd/collectd.conf &&
sudo systemctl restart collectd
```

This assumes the machine uses the same Collectd configuration directory and does not require additional interface filters.

### Additional recommendation: Use an interface whitelist

For production servers where you know which network interfaces should be monitored, a whitelist can be preferable.

For example:

```
LoadPlugin interface

<Plugin interface>
    Interface "eth0"
    Interface "wg0"
    IgnoreSelected false
</Plugin>
```

This monitors only `eth0` and `wg0`, preventing any dynamically generated interface from creating monitoring databases.

However, network interface names differ between machines, so this requires machine-specific configuration.

---

## 5. Monitoring and early detection

Even with the exclusion configured, I recommend monitoring disk usage to detect unexpected growth.

A simple manual check:

```
sudo du -sh /var/lib/rrdcached/db/localhost
```

And:

```
df -h /
```

Ideally, configure automated disk-space alerts before usage reaches critical levels, for example at 80% and 90% filesystem utilization.

This protects against other potential sources of uncontrolled disk growth, including logs, Docker images, and temporary files.

---

## Summary

||Description|
|---|---|
|**Problem**|Monitoring data consumed approximately 306 GB of disk space.|
|**Root cause**|Collectd monitored temporary Docker-style `veth` interfaces.|
|**Why it accumulated**|RRD databases persisted after virtual interfaces disappeared.|
|**Permanent fix**|Exclude `veth*` interfaces from Collectd monitoring.|
|**Cleanup**|Delete historical `interface-veth*` RRD directories after stopping the monitoring services.|
|**Prevention**|Apply the Collectd exclusion configuration during server provisioning.|
|**Additional safeguard**|Monitor filesystem utilization and alert on excessive disk usage.|

**Key takeaway:** Collectd's interface plugin should not indiscriminately monitor ephemeral network interfaces on container hosts. Exclude them or explicitly whitelist stable interfaces to prevent unbounded growth in the number of RRD databases.

**Verification status:** The updated configuration passed Collectd's configuration test on the affected server. Successful cleanup and long-term prevention have not yet been independently verified.