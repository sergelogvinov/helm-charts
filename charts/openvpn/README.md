# openvpn

![Version: 0.8.2](https://img.shields.io/badge/Version-0.8.2-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.7.10](https://img.shields.io/badge/AppVersion-2.7.10-informational?style=flat-square)

OpenVPN in kubernetes

**Homepage:** <https://github.com/sergelogvinov/helm-charts>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| sergelogvinov |  | <https://github.com/sergelogvinov> |

## Source Code

* <https://github.com/sergelogvinov/helm-charts/tree/master/charts/openvpn>
* <https://openvpn.net>

## Deploy openvpn with users

Cert manager creates a tls secrets and store in kubernetes secretes.
`clientConfigRBAC` sets RBAC policy, it allow to download openvpn config/secrets by users.

```yaml
# helm values
certManager:
  createCerts: true

  clientConfigRBAC: true
  clients:
    - user-1@example.com
    - user-2@example.com

openvpn:
  hostName: vpn.example.com

  config: |
    server 172.30.1.0 255.255.255.0
    topology p2p
    data-ciphers AES-256-GCM:AES-128-GCM
    data-ciphers-fallback AES-256-CBC

  defaultroutes: |
    push "dhcp-option DNS 172.30.1.1"
    push "route 1.1.1.1"
    push "route 8.8.8.8"
```

## Deploy openvpn with users and OTP

As previous example, we will create a tls certs and user configs.
Additionally, we will use OTP (one time password) to login on openvpn.

To create OTP key: `docker run --rm -ti --entrypoint=google-authenticator ghcr.io/sergelogvinov/openvpn:2.5.8-2 -tdfW -r 3 -R 60`

```yaml
# helm values
certManager:
  createCerts: true

  clientConfigRBAC: true
  clients:
    - user-1@example.com
    - user-2@example.com

openvpn:
  hostName: vpn.example.com
  # google-authenticator -tdfW -r 3 -R 60
  otp: PMTYASQTPLU6OKR2

  config: |
    server 172.30.1.0 255.255.255.0
    topology p2p
    data-ciphers AES-256-GCM:AES-128-GCM
    data-ciphers-fallback AES-256-CBC

  defaultroutes: |
    push "dhcp-option DNS 172.30.1.1"
    push "route 1.1.1.1"
    push "route 8.8.8.8"
```

Useful `Makefile` to download user certificates:

```Makefile
ifeq (vpn,$(firstword $(MAKECMDGOALS)))
  RUN_ARGS := $(wordlist 2,$(words $(MAKECMDGOALS)),$(MAKECMDGOALS))
  USER := $(subst .,-,$(subst @,-,$(lastword $(MAKECMDGOALS))))
  $(eval $(RUN_ARGS):;@:)
endif

.PHONY: vpn
vpn: vpn-$(USER) ## create certificate for vpn
vpn-clean:
	rm -f ca.crt ca.key client.crt client.key client.ovpn

vpn-%: ## create certificate for vpn
	kubectl --namespace vpn get secret openvpn-client-$(USER) -o jsonpath="{.data.tls\.crt}" | base64 --decode > client.crt
	kubectl --namespace vpn get secret openvpn-client-$(USER) -o jsonpath="{.data.tls\.key}" | base64 --decode > client.key
	kubectl --namespace vpn get configmap openvpn -o jsonpath="{.data.client\.conf}" > client.ovpn
```

## Network policy

The chart enables an egress NetworkPolicy by default. It allows cluster DNS on
TCP/UDP port 53 and IPv4 destinations outside `10.0.0.0/8`, `172.16.0.0/12`, and
`192.168.0.0/16` (RFC1918). IPv6 egress is allowed. Ingress is unaffected.
Cluster DNS is selected using `k8s-app: kube-dns` in the `kube-system` namespace;
customize the DNS selectors if your cluster uses different labels.

For NodeLocal DNS or a CNI that filters DNS traffic using the DNS service IP,
add the resolver address as a CIDR in `networkPolicy.dns.ipBlocks`:

```yaml
networkPolicy:
  dns:
    ipBlocks:
      - 169.254.20.10/32
```

Private service backends configured in `service.ports` require an explicit
exception in `networkPolicy.extraEgress`, for example:

```yaml
networkPolicy:
  extraEgress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: default
          podSelector:
            matchLabels:
              app: postgres
      ports:
        - port: 5432
          protocol: TCP
```

Set `networkPolicy.enabled: false` to disable the chart's policy. Enforcement
requires a CNI that supports NetworkPolicy. Other policies selecting these pods
can allow additional traffic because Kubernetes NetworkPolicies are additive.
See the [Kubernetes NetworkPolicy documentation](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| replicaCount | int | `1` |  |
| image.repository | string | `"ghcr.io/sergelogvinov/openvpn"` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.tag | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| nameOverride | string | `""` |  |
| fullnameOverride | string | `""` |  |
| certManager.createCerts | bool | `false` | Create certificates using cert-manager. |
| certManager.commonName | string | `nil` | Common name for the certificate. |
| certManager.subject | object | `{}` | Subject for the certificate. |
| certManager.clientConfigRBAC | bool | `false` | If clientConfigRBAC = true, clients list is kubernetes username. |
| certManager.clients | list | `[]` | List of clients. |
| clusterDomain | string | `nil` | Kubernetes cluster domain. |
| dns.enabled | bool | `false` | Create a DNS server in the pod. |
| dns.image.repository | string | `"registry.k8s.io/coredns/coredns"` |  |
| dns.image.pullPolicy | string | `"IfNotPresent"` |  |
| dns.image.tag | string | `"v1.14.7"` |  |
| dns.forward | string | `"forward . tls://1.1.1.1 tls://1.0.0.1 {\n  tls_servername cloudflare-dns.com\n  policy sequential\n  health_check 30s\n  expire 60s\n}\n"` |  |
| openvpn | object | `{"ca":null,"cert":null,"config":null,"defaultroutes":null,"devmtu":1400,"devtype":"tun","dh":null,"hostName":"vpn.example.com","key":null,"otp":null,"redirectGateway":false,"revoke":null,"tlsauth":null,"tlsversion":{}}` | genkey secret ta.key |
| openvpn.hostName | string | `"vpn.example.com"` | Server domain name. |
| openvpn.devtype | string | `"tun"` | Device type, tun or tap Prefer to use tun interface. |
| openvpn.devmtu | int | `1400` | Device MTU size |
| openvpn.config | string | `nil` | OpenVPN configuration file. |
| openvpn.redirectGateway | bool | `false` | Route all traffic through VPN. |
| openvpn.defaultroutes | string | `nil` | Custom routes. |
| openvpn.otp | string | `nil` | One-time password. |
| openvpn.ca | string | `nil` | Custom root certificate, if createCerts==false. |
| openvpn.cert | string | `nil` | Custom server certificate, if createCerts==false. |
| openvpn.key | string | `nil` | Custom server private key, if createCerts==false. |
| openvpn.revoke | string | `nil` | Revoke certificates. |
| openvpn.tlsversion | object | `{}` | TLS version and ciphers. |
| openvpn.tlsauth | string | `nil` | TLS authentication. openvpn --genkey secret ta.key |
| openvpn.dh | string | `nil` | Diffie-Hellman parameters. openssl dhparam -out dh2048.pem 2048 |
| podAnnotations | object | `{}` | Annotations for pod. ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| podSecurityContext | object | `{"fsGroup":101,"fsGroupChangePolicy":"OnRootMismatch","runAsGroup":101,"runAsUser":0}` | Pod Security Context. ref: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-pod |
| securityContext | object | `{"capabilities":{"add":["NET_ADMIN","MKNOD","SETUID","SETGID"],"drop":["ALL"]},"runAsGroup":101,"seccompProfile":{"type":"RuntimeDefault"}}` | Container Security Context. ref: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-pod |
| service | object | `{"annotations":{},"image":{"pullPolicy":"IfNotPresent","repository":"ghcr.io/sergelogvinov/haproxy","tag":"3.3.10-alpine3.23"},"ipFamilies":["IPv4"],"port":1190,"ports":[],"proto":"udp","type":"ClusterIP"}` | Service parameters ref: https://kubernetes.io/docs/user-guide/services/ |
| service.proto | string | `"udp"` | Protocol for service. Can be TCP, UDP or All. |
| networkPolicy | object | `{"dns":{"ipBlocks":[],"namespaceSelector":{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}},"podSelector":{"matchLabels":{"k8s-app":"kube-dns"}}},"enabled":false,"extraEgress":[]}` | Netwok policy ref: https://kubernetes.io/docs/concepts/services-networking/network-policies/ |
| networkPolicy.enabled | bool | `false` | Enable egress filtering: allow cluster DNS and non-RFC1918 destinations. |
| networkPolicy.dns.namespaceSelector | object | `{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}}` | Namespace selector for cluster DNS pods. |
| networkPolicy.dns.podSelector | object | `{"matchLabels":{"k8s-app":"kube-dns"}}` | Pod selector for cluster DNS (CoreDNS and kube-dns). |
| networkPolicy.dns.ipBlocks | list | `[]` | Additional DNS resolver CIDRs allowed on TCP/UDP port 53, for example a DNS service IP or NodeLocal DNS address. |
| networkPolicy.extraEgress | list | `[]` | Additional egress rules, for example to allow private service backends. |
| resources | object | `{"limits":{"cpu":1,"memory":"128Mi"},"requests":{"cpu":"100m","memory":"32Mi"}}` | Resource requests and limits. ref: https://kubernetes.io/docs/user-guide/compute-resources/ |
| useDaemonSet | bool | `false` | Use a daemonset instead of a deployment |
| updateStrategy | object | `{"rollingUpdate":{"maxUnavailable":1},"type":"RollingUpdate"}` | pod deployment update strategy type. ref: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment |
| nodeSelector | object | `{}` | Node labels for pod assignment. ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| tolerations | list | `[]` | Tolerations for pod assignment. ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| affinity | object | `{}` | Affinity for pod assignment. ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity |
