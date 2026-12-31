# Network monitoring

This chart is discovered by the repository's Argo CD ApplicationSet and installs
into the `network-monitoring` namespace. Prometheus discovers its `ServiceMonitor`
resources using the existing unrestricted selectors.

It scrapes SNMPv2c metrics from the router (`192.168.86.1`), UniFi switches
(`192.168.86.2`, `.3`), access points (`.4`, `.7`), and Synology NAS (`.16`).
The NAS uses the upstream `synology` module for system, disk, RAID, and storage
metrics; the other devices use `if_mib`. The UniFi controller API is polled
separately by Unpoller at `https://unifi.geekyryan.lan` (`192.168.86.78`).

## Secrets and device setup

Secrets are deliberately not rendered by this chart. Create them in the
`network-monitoring` namespace before syncing the chart:

* `snmp-exporter-config`, key `snmp.yml`: the complete SNMP Exporter config
  generated using the upstream generator, with `if_mib` and `synology` modules
  and an SNMPv2c read-only auth named `homelab_v2`. Keep the community string
  only in this config and the externally managed Kubernetes Secret. For
  example, generate the file locally and create the Secret with
  `kubectl -n network-monitoring create secret generic snmp-exporter-config
  --from-file=snmp.yml=<path-to-generated-snmp.yml>`.
* `unpoller-unifi-api`, keys `username` and `password`: the credentials for a
  dedicated local, read-only UniFi administrator with access to the required
  site(s). Create it from protected local files with
  `kubectl -n network-monitoring create secret generic unpoller-unifi-api
  --from-file=username=<path-to-username-file>
  --from-file=password=<path-to-password-file>`.

Enable SNMPv2c on the listed router, switches, APs, and NAS using a dedicated
read-only community, and restrict SNMP access to the cluster's exporter egress
addresses/network. SNMPv2c does not encrypt the community string; use SNMPv3 if
device and exporter policy later require transport-level confidentiality.
For the UniFi API, create a local read-only account in UniFi's administrator
settings and grant it access only to the required site(s). Unpoller uses HTTPS
but skips certificate validation to support self-signed controller certificates;
set `UP_UNIFI_DEFAULT_VERIFY_SSL` to `true` if the controller certificate is
trusted by the pod. No live cluster resources or device settings are changed by
this repository configuration.
