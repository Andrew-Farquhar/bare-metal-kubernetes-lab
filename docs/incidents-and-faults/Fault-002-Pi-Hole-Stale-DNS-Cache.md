# Fault: Pi-hole Stale DNS Cache

### Symptom

AdventureLog DNS resolution failed, preventing access to the WebUI.

### Cause

When AdventureLog was deployed, an HTTPRoute was created to associate `adventurelog.home` with MetalLB's IP address (`192.168.1.241`) which is used for ingress across the cluster.

To access applications using their `app.home` URLs from devices on the LAN, a corresponding local DNS record is required in Pi-hole. This is normally configured before deployment but was missed in this instance.

As a result initial queries for `adventurelog.home` were forwarded by Pi-hole to the ISP router, which returned NXDOMAIN responses. Pi-hole subsequently cached these negative responses.

A local DNS record was added which restored access initially. However, resolution failed again shortly afterwards. Further investigation showed that AAAA and HTTPS queries were still receiving the cached NXDOMAIN responses despite the A record now being present.

### Resolution

After considerably more troubleshooting than this fault deserved, Pi-hole's DNS cache was flushed and FTL's DNS service reloaded. The stale responses were cleared and resolution was restored.

### Lessons Learned

For future deployments requiring WebUI access the corresponding local DNS record must be added to Pi-hole before the application is accessed for the first time.
