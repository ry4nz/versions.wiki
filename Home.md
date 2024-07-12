| name | repo | current version | upstream version | |
| --- | --- | --- | --- | --- |
| ALERT_MANAGER_VERSION | https://www.github.com/prometheus/alertmanager | 0.27.0
export ALERT_MANAGER_VERSION | 0.27.0 / 2024-02-28 | :x: |
| BLACKBOX_VERSION | https://www.github.com/prometheus/blackbox_exporter | 0.25.0
export BLACKBOX_VERSION | 0.25.0 / 2024-04-09 | :x: |
| CADVISOR_VERSION | https://www.github.com/google/cadvisor | v0.49.1
gcr.io/cadvisor/cadvisor:${CADVISOR_VERSION}
export CADVISOR_VERSION | v0.49.1 | :x: |
| CALICO_VER | https://www.github.com/projectcalico/calico | v3.28.0
v3.28.0
calico/kube-controllers:$(CALICO_VER)
calico/node:$(CALICO_VER)
calico/cni:$(CALICO_VER)
export CALICO_VER
export CALICO_VER_WINDOWS | v3.28.0 | :x: |
| CLOUD_CONTROLLER_VER | https://www.github.com/kubernetes/cloud-provider-aws | v1.27.7
registry.k8s.io/provider-aws/cloud-controller-manager:$(CLOUD_CONTROLLER_VER)
export CLOUD_CONTROLLER_VER | v1.30.2 | :x: |
| COREDNS_VER | https://www.github.com/coredns/coredns | v1.11.1
coredns/coredns:${COREDNS_VER} | v1.11.1 | :x: |
| ETCD_COMMIT | https://www.github.com/etcd-io/etcd | v3.5.13 | v3.5.14 | :x: |
| GATEKEEPER_VERSION | https://www.github.com/open-policy-agent/gatekeeper | v3.14.2
openpolicyagent/gatekeeper:${GATEKEEPER_VERSION}
export GATEKEEPER_VERSION | v3.16.3 | :x: |
| KUBE_GMSA_WEBHOOK_VER | https://www.github.com/kubernetes-sigs/windows-gmsa | v0.8.0
registry.k8s.io/gmsa-webhook/k8s-gmsa-webhook:$(KUBE_GMSA_WEBHOOK_VER) | v0.8.0 | :x: |
| KUBE_INGRESS_CONTROLLER_VER | https://www.github.com/kubernetes/ingress-nginx | v1.10.1
$(K8S_REGISTRY_URL)/ingress-nginx/controller:${KUBE_INGRESS_CONTROLLER_VER}
export KUBE_INGRESS_CONTROLLER_VER | controller-1.11.0 | :x: |
| KUBE_STATE_METRICS_VERSION | https://www.github.com/kubernetes/kube-state-metrics | v2.12.0
registry.k8s.io/kube-state-metrics/kube-state-metrics:${KUBE_STATE_METRICS_VERSION}
export KUBE_STATE_METRICS_VERSION | v2.12.0 / 2024-04-02 | :x: |
| METALLB_VERSION | https://www.github.com/metallb/metallb | v0.14.5
quay.io/metallb/speaker:${METALLB_VERSION}
quay.io/metallb/controller:${METALLB_VERSION}
export METALLB_VERSION | v0.14.5 | :x: |
| MULTUS_CNI_VERSION | https://www.github.com/k8snetworkplumbingwg/multus-cni | e2e8cfb
export MULTUS_CNI_VERSION | v4.0.2 | :x: |
| NODE_EXPORTER_VERSION | https://www.github.com/prometheus/node_exporter | d333366
export NODE_EXPORTER_VERSION | 1.8.1 / 2024-05-16 | :x: |
| NODE_FEATURE_DISCOVERY_COMMIT | https://www.github.com/kubernetes-sigs/node-feature-discovery | v0.13.6 | v0.16.2 | :x: |
| NODE_LOCAL_DNS_VERSION | https://www.github.com/kubernetes/dns | 1.23.1
k8s.gcr.io/dns/k8s-dns-node-cache:${NODE_LOCAL_DNS_VERSION}
export NODE_LOCAL_DNS_VERSION | 1.23.1 | :x: |
| NVIDIA_GPU_DISCOVERY_COMMIT | https://www.github.com/NVIDIA/gpu-feature-discovery | v0.8.2 | v0.8.2 | :white_check_mark: |
| NVIDIA_PLUGIN_COMMIT | https://www.github.com/GoogleCloudPlatform/container-engine-accelerators | 0d8326a |  | :x: |
| PROMETHEUS_VERSION | https://www.github.com/prometheus/prometheus | 2.48.0
export PROMETHEUS_VERSION | 2.53.1 / 2024-07-10 | :x: |
