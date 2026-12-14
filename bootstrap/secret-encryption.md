# Kubernetes Secrets Encryption at Rest

## Overview

Encryption at rest was introduced for Secrets stored in etcd across all control-plane nodes, providing an additional layer of protection for sensitive cluster data and preventing Secret values from being stored in plaintext within the etcd datastore.

## Implementation

The encryption configuration was added to `/etc/kubernetes/enc/enc.yaml` (with a template available in `bootstrap/enc.yaml`). This was mounted into the kube-apiserver using a volume and volumeMount in `/etc/kubernetes/manifests/kube-apiserver.yaml`. The `--encryption-provider-config=/etc/kubernetes/enc/enc.yaml` argument was also added to the API server configuration.

Once the manifest was updated, Kubernetes automatically recreated the kube-apiserver pod on that node. This process was repeated across all three control-plane nodes. The existing Secrets were then rewritten using `kubectl get secrets --all-namespaces -o json | kubectl replace -f -` to ensure they were encrypted using the new provider. The same encryption key and configuration were deployed to all three nodes, allowing any API server to decrypt Secrets regardless of which control-plane node handles the request.

## Verification

The stored Secret values were inspected directly in etcd using `etcdctl` to confirm encryption was working. The expected `k8s:enc:secretbox:v1:key1` prefix was observed, confirming that the SecretBox provider was being used.
