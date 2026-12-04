# test-nfs

A test of NFS-backed storage: an nginx pod that serves its pages from a shared (ReadWriteMany) volume claim.

## What is here

| File | What it holds |
|------|---------------|
| `deploy/pvc.yaml` | The claim `test-claim`: 1Mi, ReadWriteMany, on the storage class `nfs-client` |
| `deploy/test-pod.yaml` | The Pod `test-pod` in the namespace `dev`: nginx on port 80, with the claim mounted at `/usr/share/nginx/html` |
| `deploy/svc-test.yaml` | The Service `svc-test` on port 80. Its selector asks for `run: test-pod` and for `app.kubernetes.io/instance: test-nfs-app`, a label the pod manifest does not carry itself (Argo CD's label tracking adds it for an Application named `test-nfs-app`) |
| `code/codeapp-code.txt` | An empty placeholder |

The claim needs a storage class called `nfs-client` on the cluster.

## How it was deployed

By Argo CD. The Application `test-nfs-app` in the GitOps repository `cd-wodgenet` pointed at this repository's `deploy` folder and deployed it to the namespace `dev`.

## State

Dormant, as checked on 4th December 2026. The only Applications that point here are in the archived folder of the old c1 cluster (its `minimum` and `full-llm` postures under `clusters-k8s/archive/c1/argo/posture/` in `cd-wodgenet`), and no current cluster deploys it.
