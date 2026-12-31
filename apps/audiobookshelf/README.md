## Audiobookshelf

### Overview
Audiobookshelf is used to organize and playback self-hosted audiobooks and podcasts. 

### Deployment
- Namespace: apps
- Image/version: ghcr.io/advplyr/audiobookshelf:latest
- Replicas: 1
- Storage: 1 Longhorn provisioned PVC for application data and 1 NFS PVC mounted for media storage
- Networking: Exposed via Gateway API (HTTPRoute). Local DNS record provided via Pi-Hole.

### Configuration
Resource requests and limits intentionally kept reasonably small for a media playback service. Application Data PVC also kept quite small at 500Mi due to limited storage capacity within the cluster. 

### Validation
Following deployment of supporting components (PV, PVCs, Service, HTTPRoute), the deployment itself was created. See ```docs/incidents-and-faults/Fault-003-Audiobookshelf-deployment-issues.md``` for initial deployment issues.

Once initial issues were resolved, validated pod was running and ready and tested access via ```http://audiobookshelf.home```. Library was mounted and scanned and playback tested successfully. 