## Fault-003 – Audiobookshelf Deployment Issues

### Symptoms
Initial deployment resulted in a Pod stuck in `Pending`. Following resolution of scheduling issues, the application was redeployed but failed due to a failing probe. Following a workaround the pod deployed successfully and became ready, however, returned Bad Gateway when accessed through its HTTPRoute.

### Investigation

**1. Pod Scheduling**
- Inspected Pod events and scheduler output.
- Identified insufficient available requested resources across eligible nodes.
- Discovered node02 and node03 still had control-plane taints.
- Removed the unnecessary taints allowing workloads to schedule on those nodes.

**2. Pod Failing**
- Inspected Pod events and found failing probe
- Edited deployment to remove probes as workaround
- Due to replicaset configuration, failed pod could not be reaped before new pod became ready. New pod could stuck in `Pending` as previous pod had PVC mounted
- Scaled deployment replicas to 0 and then back to 1
- Pod deployed successfully and marked `Ready`

**3. Application Connectivity**
- Confirmed Pi-hole DNS record was correct.
- Confirmed HTTPRoute selector and Service endpoints were correct.
- Tested connectivity directly against the Service ClusterIP.
- Identified incorrect container port configuration.

### Root Causes
- Scheduling constraints: control-plane taints prevented scheduling on node02 and node03, while remaining eligible nodes lacked sufficient allocatable requested resources.
- Container port mismatch: Audiobookshelf listens on port 80 internally, but the Deployment and Service were configured around port 13378. This also drove the failing probes as they were configured to point to port 13378 also.

### Resolution
- Removed unintended control-plane taints from node02 and node03.
- Corrected container port to 80.
- Updated Service `targetPort` and health probe ports accordingly.

### Validation
- Confirmed Pod successfully scheduled and reached Ready state.
- Confirmed Service connectivity.
- Successfully accessed Audiobookshelf through its HTTPRoute.
- Validated library scanning and audiobook playback.
