
This page lists every place where Zeabur OSS depends on cryptography: what each place protects,
which algorithm it uses today, who holds the keys, and who can change them. We need this list
before we can move any of these places to post-quantum algorithms (the plan is in [#1375](https://github.com/zeabur-oss/zeabur/issues/1375)). A
change to one algorithm often breaks a peer that nobody remembered, so the list also names the
other side of each connection and the versions it supports.

## How to read an entry

Each entry starts with a short summary: what happens, whether it is already post-quantum safe,
and what someone must do about it. The details follow, and answer the same questions every time:

- **What it protects**: the data or the action that the cryptography keeps safe.
- **Algorithm**: the algorithm in use. For a connection, this is what the two sides agreed on.
- **Software**: the program or library that does the work, with its version.
- **When it runs**: at install, on every request, once a day, and so on.
- **Keys**: where the key or the trusted certificate is stored, and who replaces it.
- **Other side**: the clients or servers it talks to, and what they support.
- **Open questions**: what we do not know yet.

A value can come from three places, and the entry says which, because it decides who can change
it:

- **We set it**: our code or configuration chooses it, so we can change it in a release.
- **We saw it**: we read it on a running system. It can change when an upstream version changes.
- **Upstream sets it**: a dependency or the operator's own system chooses it. We can only
  document it or ask upstream.

Links to code point to a fixed commit, so they still show the same lines after the code changes.

## Identity, OIDC and JWT

Not written yet: [zeabur-oss/identity#286](https://github.com/zeabur-oss/identity/issues/286).

## Kubernetes authentication

**In short.** A person signs in through Zeabur Identity, a Pod presents a service-account token,
and control-plane components use certificates. Each has its own signing keys and rotation owner.
The defaults below use classical signatures. Changing the Identity key leaves the other two
paths unchanged. None of these defaults provides post-quantum authentication.

**Software and evidence.** This is a source review for [#1385](https://github.com/zeabur-oss/zeabur/issues/1385).
The examples use [K3s v1.36.0+k3s1](https://github.com/k3s-io/k3s/tree/09347304fd829ba8e9378bb16fe20bacba939e27),
[RKE2 v1.36.0+rke2r1](https://github.com/rancher/rke2/blob/9ffd006828b8824adf130458fde78909f611e5e0/go.mod#L77)
and an operator-managed [Kubernetes v1.36.0](https://github.com/kubernetes/kubernetes/tree/ecf6decece6a6de25a57aad9ba90b6ce580f6f78)
cluster built with kubeadm. These are reference builds. No live cluster, custom CA or provider
configuration was sampled. “Upstream sets it” includes choices made by the cluster operator.

### Identity access token

**What it protects.** The API server verifies who made a request and maps the user's name,
groups and UID. Kubernetes authorization then decides what the user can do.

**Algorithm and software.** We set the [Identity signing default](https://github.com/zeabur-oss/identity/blob/dfea83c0969296c0131514bebddfe1702f7186a4/crates/zeabur-identity-keys/README.md#L26-L43)
to ES256 (P-256). Identity also has an RS256 key ring for OIDC.
Our [authentication configuration](https://github.com/zeabur-oss/identity/blob/dfea83c0969296c0131514bebddfe1702f7186a4/crates/zeabur-identity-k8s/src/kube_config.rs#L344-L389)
checks the issuer, accepted audiences, `client_id` and token lifetime. An Identity ID token
lacks the required `client_id`.

Upstream sets the verifier. All three reference builds use the same
[structured configuration path](https://github.com/kubernetes/kubernetes/blob/ecf6decece6a6de25a57aad9ba90b6ce580f6f78/pkg/kubeapiserver/options/authentication.go#L517-L530)
and [algorithm list](https://github.com/k3s-io/kubernetes/blob/97c892fc746ed3d273ad1ea58a9f1ecc2cf733ad/staging/src/k8s.io/apiserver/plugin/pkg/authenticator/token/oidc/oidc.go#L242-L257).
They allow RS256, RS384, RS512, ES256, ES384, ES512, PS256, PS384 and PS512.
The issuer must publish a matching public key. The [legacy OIDC flags](https://github.com/kubernetes/kubernetes/blob/ecf6decece6a6de25a57aad9ba90b6ce580f6f78/pkg/kubeapiserver/options/authentication.go#L205-L213)
default to RS256 alone, which excludes the Identity default.

**When it runs and other side.** Clients send access tokens to kube-apiserver. It checks
signatures against the issuer's cached public keys and contacts discovery and JWKS endpoints
to obtain keys. The operator chooses how each API server reaches the issuer.

| Install | Operator control over the verifier |
|---|---|
| K3s | Pass the generated file through `kube-apiserver-arg` on every server. Internal discovery needs the embedded agent. |
| RKE2 | Pass the same argument and mount the configuration directory read-only in the API server container. |
| Operator-managed kubeadm | Supply `--authentication-config` and make the file visible to the static Pod. Remove conflicting OIDC flags and review anonymous access. |
| Provider-hosted example, Amazon EKS | The provider exposes issuer, audience and claim mappings. Its documented interface requires public discovery and does not expose the full file or algorithm selector. |

Sources for operator controls are [Identity's installation instructions](https://github.com/zeabur-oss/identity/blob/dfea83c0969296c0131514bebddfe1702f7186a4/crates/zeabur-identity-k8s/src/kube_config.rs#L408-L435)
and [Amazon EKS OIDC settings](https://docs.aws.amazon.com/eks/latest/userguide/authenticate-oidc-identity-provider.html).

**Keys.** We store signing keys in a Kubernetes Secret. Identity's key manager publishes each
public key 24 hours before use, signs for seven days and retains it for another 24 hours by
default. The cluster operator controls discovery trust. Internal discovery embeds the CA in the
configuration. Public discovery relies on the control plane's trust store.

**Open questions.** Kubernetes SIG Auth owns adding ML-DSA to the verifier. The Identity team
owns proving overlap and rollback with a real API server under [#1375](https://github.com/zeabur-oss/zeabur/issues/1375).
AWS owns the EKS verifier policy. Its documented settings alone cannot establish ES256 support
or equivalence to Identity's claim checks.

### Projected service-account token

**What it protects.** A workload proves its service-account identity to the API server or
another audience. This issuer has its own keys, independent of Identity.

**When it runs and other side.** Upstream sets the [projection lifecycle](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#serviceaccount-token-volume-projection).
The kubelet requests a Pod-bound token through TokenRequest and refreshes the mounted file
as it ages. The application must reread the file. The workload owner can request an audience
and lifetime subject to server policy. Refreshing a token leaves the signing key unchanged.

**Algorithm, software and keys** (upstream sets it). The [Kubernetes signer](https://github.com/kubernetes/kubernetes/blob/ecf6decece6a6de25a57aad9ba90b6ce580f6f78/pkg/serviceaccount/jwt.go#L114-L168)
uses RS256 with an RSA key, or ES256, ES384 or ES512 with the corresponding EC curve.

| Install | New local key and default signature | Who replaces it |
|---|---|---|
| K3s | RSA-2048, RS256. The first key in `server/tls/service.key` supplies `service.current.key`. | Cluster operator uses K3s CA rotation tooling and retains old verification keys during overlap. |
| RKE2 | RSA-2048, RS256. The same key selection runs under RKE2's data directory. | Cluster operator uses RKE2 CA rotation tooling with the same overlap requirement. |
| Operator-managed kubeadm | RSA-2048, RS256 by default. kubeadm reuses an existing key or generates `sa.key` and `sa.pub` under `/etc/kubernetes/pki`. | Control-plane operator manages signing and verification keys separately from certificate renewal. An external signer owns its own keys when configured. |

[K3s key creation](https://github.com/k3s-io/k3s/blob/09347304fd829ba8e9378bb16fe20bacba939e27/pkg/daemons/control/deps/deps.go#L695-L726)
and [RKE2's pinned K3s revision](https://github.com/k3s-io/k3s/blob/7bbbf7c9b258b049ec8d29e26556caecafa9f880/pkg/daemons/control/deps/deps.go#L695-L726)
call [dynamiclistener v0.7.5](https://github.com/rancher/dynamiclistener/blob/974e2ce213b415dc5a272746d559b379a58794b4/cert/cert.go#L46-L72).
The [API server arguments](https://github.com/k3s-io/k3s/blob/09347304fd829ba8e9378bb16fe20bacba939e27/pkg/daemons/control/server.go#L227-L247)
separate the signing key from the verification bundle.
[kubeadm key generation](https://github.com/kubernetes/kubernetes/blob/ecf6decece6a6de25a57aad9ba90b6ce580f6f78/cmd/kubeadm/app/phases/certs/certs.go#L71-L102)
uses the cluster's key algorithm.

**Open questions.** The cluster operator or hosted provider owns the actual key type,
external signer choice and overlap period. Kubernetes SIG Auth owns the
[external signing interface](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/#control-plane-details).
A hosted cluster needs its own evidence before assigning it a local signer default.

### X.509 credentials

**What it protects and when it runs.** At connection setup each peer verifies the certificate
chain. Client certificates identify callers. Serving certificates identify endpoints. A
kubeconfig can hold a client certificate, a bearer token or a command that obtains credentials.
Only the certificate case follows the client-certificate lifecycle below.

**Algorithm and software** (upstream sets it). K3s and RKE2 generate ECDSA P-256 keys through
[the certificate path](https://github.com/k3s-io/k3s/blob/09347304fd829ba8e9378bb16fe20bacba939e27/pkg/daemons/control/deps/deps.go#L636-L658),
[dynamiclistener's key loader](https://github.com/rancher/dynamiclistener/blob/974e2ce213b415dc5a272746d559b379a58794b4/cert/io.go#L87-L105)
and [P-256 generator](https://github.com/rancher/dynamiclistener/blob/974e2ce213b415dc5a272746d559b379a58794b4/cert/cert.go#L156-L165).
[kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/) defaults to
RSA-2048 and allows operator-selected keys. A leaf's public key alone does not establish the
issuer's signature algorithm or the TLS key exchange.

**Keys and other side** (upstream sets it). The table maps
[K3s and RKE2 credentials](https://github.com/k3s-io/k3s/blob/09347304fd829ba8e9378bb16fe20bacba939e27/pkg/daemons/control/deps/deps.go#L101-L170)
to the [Kubernetes PKI roles](https://kubernetes.io/docs/setup/best-practices/certificates/).
Entries apply only when that component and credential exist. Each leaf has its own private key
unless a distribution reuses one.

| Credential | Holder and peer | Trust and rotation |
|---|---|---|
| Admin client | Administrator's kubeconfig → API server | Client CA. The administrator refreshes exported copies after renewal. |
| Supervisor client | K3s or RKE2 supervisor → API server | Client CA, distribution lifecycle. |
| Controller manager client | Controller manager → API server | Client CA, control-plane lifecycle. |
| Scheduler client | Scheduler → API server | Client CA, control-plane lifecycle. |
| Cloud controller client | Cloud controller → API server | Client CA, distribution lifecycle when bundled. |
| Distribution controller client | K3s or RKE2 agent controller → API server | Client CA, distribution lifecycle. |
| kube-proxy client | Node proxy → API server | Client CA where provisioned. kubeadm can use a service account instead. |
| Kubelet client | Node → API server | Client CA, distribution lifecycle or kubelet client CSR rotation. |
| API server client | API server → kubelet | Client CA. K3s and RKE2 [use the API server client key](https://github.com/k3s-io/k3s/blob/09347304fd829ba8e9378bb16fe20bacba939e27/pkg/daemons/control/server.go#L250-L260) for this role. |
| Aggregation proxy client | API server → extension API servers | Request-header or front-proxy CA, control-plane lifecycle. |
| API serving | API server → Kubernetes clients | Server CA distributed in kubeconfigs and Pod trust bundles. |
| Kubelet serving | Kubelet → API server and metrics clients | Distribution server CA or operator-managed serving certificate. Serving CSRs need separate approval. |
| Scheduler serving | Scheduler → health and metrics clients | Distribution server CA where provisioned. |
| Controller manager serving | Controller manager → health and metrics clients | Distribution server CA where provisioned. |
| etcd client | Control plane → etcd | etcd server CA, datastore operator. |
| etcd server | etcd → datastore clients | etcd server CA, datastore operator. |
| etcd peer | etcd member ↔ other members | etcd peer CA in K3s and RKE2. kubeadm normally shares the etcd CA. |

**Rotation owners.** [K3s](https://docs.k3s.io/cli/certificate) and
[RKE2](https://docs.rke2.io/security/certificates) keep server PKI under their data directory's
`server/tls`. Each distribution renews its one-year leaves on startup within 120 days of expiry,
reusing keys. The operator uses `certificate rotate` for fresh leaf keys. The client, server,
request-header, etcd server and etcd peer CAs have separate trust roles. Default ten-year CAs
require operator-led `certificate rotate-ca`. The datastore holds the authoritative bootstrap
copy. External datastore credentials follow the datastore owner's policy.

With [kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/),
the operator renews control-plane leaves during upgrades or with `kubeadm certs renew`.
The main CA signs client and server credentials by default. The front-proxy and etcd CAs
are separate. The operator or external PKI owner must plan CA replacement. Kubelet client
rotation uses the CSR API. A provider-hosted control plane delegates these decisions to the
provider, while the client owner maintains local kubeconfigs.

**Open questions.** The distribution maintainer or hosted provider owns evidence for each
installed certificate chain, its signature algorithms and its renewal policy. The cluster
operator owns custom CA choices, exported kubeconfig copies and serving CSR approval.
Kubernetes SIG Auth and the Go X.509 maintainers own support for new signature algorithms.

## TLS

**In short.** Every server we measured uses the post-quantum hybrid key exchange `X25519MLKEM768`
when the client offers it, and every connection between our own programs and Kubernetes that we
recorded used it. A client without it still gets a classical connection. All certificates use
classical signatures (RSA or ECDSA). So a recording of today's traffic is protected against a later
quantum computer when both sides are recent, but the proof of who the server is, is not
post-quantum.

### How we measured

2026-12-25, on one server with released builds: Zeabur v0.3.15, Zeabur Identity v0.3.16 and
Zeatend v0.2.1 with K3s v1.37.4+k3s1, its packaged Traefik 3.8.1, and cert-manager v1.22.0. A private
CA signed the public addresses, because Let's Encrypt could not reach the machine. OpenSSL 3.5.5
played the clients. The script is `scripts/tls-facts.sh` in zeabur-oss/zeabur; it prints the tables
below for any list of servers, and from a recording of real connections.

Not measured: RKE2 and its ingress controller, a cloud load balancer in front, a chain from Let's
Encrypt, browsers, and Zeabur Builder with its registry.

### Which clients each server accepts

All values in this table are **we saw it**. “Classical client” offers only `X25519` and P-256.

| Server | Hybrid client | Classical client | TLS 1.2 client | TLS 1.1 client |
|---|---|---|---|---|
| Traefik: Ingress of Zeabur and of Identity | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |
| Traefik: Gateway listener | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |
| Zeabur Proxy | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |
| Identity, listener inside the cluster | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, P-384 | refused |
| kube-apiserver | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |
| kubelet | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |
| cert-manager webhook | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |
| metrics-server | TLS 1.3, `X25519MLKEM768` | TLS 1.3, `X25519` | TLS 1.2, `X25519` | refused |

TLS 1.2 has no hybrid key exchange, so a TLS 1.2 client always gets a classical one. Traefik,
Zeabur Proxy, Identity, kube-apiserver, the kubelet and the cert-manager webhook also refused a TLS
1.2 client that offered only RSA key exchange, so a stolen certificate key does not open old
recordings. The suites with TLS 1.3 were `TLS_AES_256_GCM_SHA384` for Zeabur Proxy and Identity,
and `TLS_AES_128_GCM_SHA256` for the others.

### What our programs agree on as clients

We saw it: a recording while each program restarted. Every connection in it used TLS 1.3 with
`X25519MLKEM768`.

| Client | Servers |
|---|---|
| Zeabur | kube-apiserver; Identity through the Ingress; `oss-catalog.zeabur.com` |
| Zeabur Identity | kube-apiserver |
| kube-apiserver | Identity's listener inside the cluster, for its signing keys; the kubelet; the cert-manager webhook; metrics-server |
| Traefik, cert-manager, metrics-server, CoreDNS, local-path-provisioner | kube-apiserver |

Zeabur and Identity also offer P-384, `X25519` and P-256, so they can still talk to an older server.

Not recorded: Zeabur's connection to Zeabur Proxy, which opens only when a signed-in person reads logs
or usage history, and Identity's connections to outside sign-in providers. Both use the same
rustls defaults as the connections above
([proxy.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur/src/proxy.rs#L59-L67), [http.rs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-signin/src/upstream/http.rs#L54-L58)).

### Public addresses: Ingress or Gateway

**What it protects.** Everything a person sends to Zeabur and Zeabur Identity in the browser: the session, tokens, and
values of Secrets they read or write. It must stay confidential for as long as those values
are in use, so this is the first place where the hybrid key exchange matters.

**Algorithm.** Upstream sets it: Traefik with Go's defaults. The chart sets no TLS option on the
[Ingress](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/deploy/chart/zeabur/templates/ingress.yaml). The browser decides whether the connection is
hybrid.

**Keys.** cert-manager makes the certificate from the
[ClusterIssuer that the chart names](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/deploy/chart/zeabur/values.yaml#L254-L261), `letsencrypt` by default. We saw
a 2048-bit RSA key, valid for 90 days, for the Ingress and the Gateway. The signature on it is the CA's choice.

**Other side.** Browsers, `zeaburctl`, Zeabur itself when it signs people in, and kube-apiserver
when it was set up with `--discovery public`.

### Zeabur Proxy

**What it protects.** Log and usage queries from Zeabur, with the person's own token.

**Algorithm and software.** We set it: rustls's defaults with aws-lc-rs, TLS 1.3 and 1.2
([tls.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-proxy/src/tls.rs#L46-L53)). Zeabur
trusts only the proxy's own CA.

**Keys.** The chart makes [a CA and a certificate for ten years](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/deploy/chart/zeabur/templates/proxy.yaml#L23-L24). We saw a 2048-bit RSA key,
signed with RSA and SHA-256. To replace both, delete the Secret, upgrade and restart both
Deployments, or bring your own Secret
([values.yaml](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/deploy/chart/zeabur/values.yaml#L227-L234)). `proxy.enabled` is off by default.

### Identity discovery inside the cluster

**What it protects.** kube-apiserver reads the keys that verify people's tokens here. The keys are
public; what matters is that they are the right ones, so the certificate matters more than the key
exchange.

**Algorithm and software.** We set it: rustls's defaults with aws-lc-rs, TLS 1.3 and 1.2
([listener.rs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-tls/src/listener.rs#L55-L66)).

**Keys.** cert-manager makes a CA and a certificate, both
[ECDSA P-256](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-k8s/src/internal_tls.rs#L119-L121). We saw P-256 with ECDSA and SHA-256, valid for 90 days.
kube-apiserver's configuration holds the CA certificate, and [renewal keeps the CA's key](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-k8s/src/internal_tls.rs#L16-L18), so
that configuration works until the CA certificate in it expires. A new CA key needs a new
configuration on every control-plane server.

### Kubernetes

**What it protects.** Every read and write of the cluster, Secrets included.

**Algorithm.** Upstream sets it: Go's defaults in kube-apiserver and the kubelet.

**Keys.** K3s makes them. We saw an ECDSA P-256 server certificate for one year, signed by a
P-256 CA for ten years, for both kube-apiserver and the kubelet. See [X.509 credentials](#x509-credentials).

### Older clients

What the released versions do: TLS 1.3 with the hybrid first, then classical groups, then TLS 1.2
with a temporary key. TLS 1.1 and older are refused.

**Open questions.**

- How long do classical groups and TLS 1.2 stay allowed? This is a decision of the maintainers and
  not made yet: [#1386](https://github.com/zeabur-oss/zeabur/issues/1386).

### Builder: Git and the GitHub API over HTTPS

**Changed since.** The controller's values below are from 2026-12-06, with rustls 0.23.46. Builder
v0.3.10 has rustls 0.23.49, which offers `X25519MLKEM768` first and ignores `prefer-post-quantum`, so
the open question at the end is settled. See [Dependencies](#dependencies).

**In short.** The Builder controller reads Git refs and calls the GitHub API over HTTPS with
rustls; the build Job clones over HTTPS with curl. All connections we saw used TLS 1.3. GitLab and
Bitbucket agreed on the post-quantum hybrid `X25519MLKEM768` with both clients; GitHub chose
classical `X25519`. The controller offers the hybrid last; turning on rustls's
`prefer-post-quantum` would offer it first, which is our decision. For GitHub, only GitHub can
make the connection post-quantum.

**What it protects.** Git over HTTPS (the controller's ref reads and the Job's clone), GitHub App
installation tokens and commit statuses.

**Algorithm.**

- Controller (we set it): rustls's safe defaults (TLS 1.3 and 1.2) with aws-lc-rs's default
  group order, `X25519MLKEM768` last, because `prefer-post-quantum` is off
  ([remote.rs](https://github.com/zeabur-oss/builder/blob/f6d1bb772841be8b5a7eff5d4e9c94afbe677b85/crates/zeabur-builder/src/remote.rs#L111-L139)).
- Controller (we saw it, 2026-12-06): TLS 1.3 `TLS13_AES_128_GCM_SHA256` with `X25519` at
  github.com and api.github.com; TLS 1.3 `TLS13_AES_256_GCM_SHA384` with `X25519MLKEM768` at
  gitlab.com and bitbucket.org, which choose it even though rustls offers it last.
- Job (we saw it, 2026-12-06): TLS 1.3 `TLS_AES_128_GCM_SHA256` with `x25519` at github.com;
  `X25519MLKEM768` at gitlab.com and bitbucket.org. Upstream sets it: curl's defaults.

**Software.** Controller (we set it): rustls 0.23.46 with aws-lc-rs, hyper-rustls 0.27.10,
trusted roots from `rustls-native-certs`. Job (we saw it): libcurl 8.23.0 with OpenSSL 3.5.9.

**When it runs.** Every poll and every `BuildRun` of an HTTPS source; every GitHub App token
request and commit status.

**Keys** (upstream sets it). The CA bundle in each image, replaced with the image. A source can
add its own CA bundle for a self-hosted server.

**Other side** (we saw it). github.com, api.github.com, gitlab.com, bitbucket.org, and
self-hosted Git servers.

**Open questions.**

- Should the controller turn on rustls's `prefer-post-quantum`? github.com would still choose
  `X25519` until it supports the hybrid.

## SSH

### Builder: the controller reads Git refs over SSH

**Changed since.** The observations below are from 2026-12-06, with russh 0.65.4. Builder v0.3.10 has
russh 0.66.1 without ML-KEM and ECDSA, so its key exchange is the classical `curve25519-sha256`, and a
server that proves itself with an ECDSA key fails
([zeabur-oss/builder#396](https://github.com/zeabur-oss/builder/issues/396)). See [Dependencies](#dependencies).

**In short.** When a `Build` uses a `git@` or `ssh://` source, the Builder controller connects to
the Git server itself to find the commit to build. It speaks SSH through the Rust library russh,
which offers the post-quantum hybrid `mlkem768x25519-sha256` first; GitHub, GitLab and Bitbucket
all agreed on it, so this connection is already post-quantum for its key exchange. The server's
host key and the deploy key are still Ed25519 or ECDSA signatures, which are not post-quantum.
Nobody must act now. The namespace owner keeps `known_hosts` and the deploy key up to date.

The controller reads the ref advertisement itself
([ssh.rs](https://github.com/zeabur-oss/builder/blob/f6d1bb772841be8b5a7eff5d4e9c94afbe677b85/crates/zeabur-builder/src/ssh.rs#L93-L115)).

**What it protects.** That the refs come from the real Git server, the deploy key's sign-in, and
the ref list on the way.

**Algorithm** (we saw it, 2026-12-06). Key exchange `mlkem768x25519-sha256`, encryption
`chacha20-poly1305@openssh.com`, host key `ssh-ed25519`, with github.com, gitlab.com and
bitbucket.org. We set the host-key algorithms: only the Ed25519 and ECDSA keys that `known_hosts`
lists for the host, in file order; RSA keys are skipped
([ssh.rs](https://github.com/zeabur-oss/builder/blob/f6d1bb772841be8b5a7eff5d4e9c94afbe677b85/crates/zeabur-builder/src/ssh.rs#L53-L82)).
Upstream sets the key exchange list: we take russh's default, which starts with the hybrid.

**Software** (upstream sets it). russh 0.65.4 with its `aws-lc-rs` feature and no RSA. The
ML-KEM half comes from the RustCrypto crate `ml-kem` 0.3.4 and X25519 from `curve25519-dalek`,
not from aws-lc-rs.

**When it runs.** On every poll of a `Build` with an SSH source, and when a `BuildRun` resolves
its commit.

**Keys** (we set it). The `kubernetes.io/ssh-auth` Secret that `spec.source.git.credentialsRef`
names, in the `Build`'s namespace: `ssh-privatekey` (an unencrypted OpenSSH key) and
`known_hosts`. The namespace owner writes and replaces both; Builder does not. If the server shows
a host key that `known_hosts` does not list, `SourceReady` fails and the controller logs the key's
SHA-256 fingerprint.

**Other side** (we saw it). github.com, gitlab.com, bitbucket.org, and self-hosted servers. The
host keys we saw: github.com `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`, gitlab.com
`SHA256:eUXGGm1YGsMAS7vkcx6JOJdOGHPem5gQp4taiCfCLB8`, bitbucket.org
`SHA256:ybgmFkzwOSotHTHLJgHO0QN8L0xErw6vd0VhFA9m3SM`, all Ed25519. A self-hosted server with an
older OpenSSH falls back to `curve25519-sha256`, which russh also offers.

**Open questions.**

- The ML-KEM code is not from aws-lc-rs, our one crypto backend. Should we switch when russh can
  use aws-lc-rs for it?

### Builder: the build Job clones over SSH

**In short.** Each build runs in a Kubernetes Job whose first step clones the repository with
`git` and the image's OpenSSH client. Builder sets no algorithm here, only strict host-key
checking against the same `known_hosts`. OpenSSH 10.2 offers `mlkem768x25519-sha256` first, and
GitHub, GitLab and Bitbucket agreed on it, so the clone is post-quantum for its key exchange too.
Nobody must act; a newer clone image brings upstream's newer defaults.

The clone step sets
`GIT_SSH_COMMAND="ssh -i /tmp/id -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes -o UserKnownHostsFile=/etc/zeabur-builder/git/known_hosts"`
([lib.rs](https://github.com/zeabur-oss/builder/blob/f6d1bb772841be8b5a7eff5d4e9c94afbe677b85/crates/zeabur-builder-jobspec/src/lib.rs#L410)).

**What it protects.** That the source comes from the real Git server, the deploy key's sign-in,
and the source code and its submodules on the way.

**Algorithm** (we saw it, 2026-12-06). Key exchange `mlkem768x25519-sha256` with github.com,
gitlab.com and bitbucket.org. Upstream sets it: these are OpenSSH's defaults.

**Software** (we saw it). OpenSSH_10.2p1 with OpenSSL 3.5.9 and git 2.52.0, in the clone image
(Alpine, from `moby/buildkit:v0.34.2`).

**When it runs.** Once per `BuildRun` with an SSH source.

**Keys** (we set it). The same Secret, mounted at `/etc/zeabur-builder/git/`. With
`StrictHostKeyChecking=yes`, a host key that `known_hosts` does not list stops the clone.

**Other side.** As for the controller.

**Open questions.** None.

#### Replacing a host key or a deploy key

Both SSH clients accept any key that `known_hosts` lists for the host (we set it). So:

- **When a Git host replaces its host key**, add the new key to `known_hosts` next to the old
  one. Both clients then accept either key while the host changes over. Remove the old key after
  the host has dropped it. If `known_hosts` has only the old key, the next poll fails
  `SourceReady` with the new key's fingerprint, and the Job's clone fails.
- **To replace a deploy key**, add the new public key to the repository, put the new private key
  in the Secret's `ssh-privatekey`, then remove the old public key. The controller reads the
  Secret on each poll and each Job mounts it when it starts, so nothing restarts.

Unit tests cover the controller's side: it accepts only listed keys
([ssh.rs](https://github.com/zeabur-oss/builder/blob/f6d1bb772841be8b5a7eff5d4e9c94afbe677b85/crates/zeabur-builder/src/ssh.rs#L254-L300)).

### Zeatend: the operator's SSH session to a server

**In short.** Zeatend does not use SSH itself. The operator logs in to each server with their
own SSH client and runs `zeatend` there as root. So the SSH session belongs to the operator's
computer and the server's operating system, not to Zeatend. Both sides that we tested support
the post-quantum key exchange `mlkem768x25519-sha256`, but the macOS client prefers a classical
one, so the session is classical unless the operator asks for the post-quantum one. Zeatend
cannot change this; its docs could tell operators how.

Zeatend has no SSH library among its dependencies, and its docs tell the operator to run it as
root on each server
([commands](https://github.com/zeabur-oss/zeatend/blob/e0c61c34c5f40291e14d051562a672c94dcf03cc/docs/reference/commands.mdx#L6)).

**What it protects.** The operator's shell on the server, from which they install, join,
upgrade, check or uninstall with `zeatend`.

**Algorithm** (we saw it, 2026-12-06). With the client's default settings, the key exchange was
`ecdh-sha2-nistp256`, which is not post-quantum. With
`ssh -o KexAlgorithms=mlkem768x25519-sha256`, the same two machines agreed on the post-quantum
hybrid instead. In both cases the server proved its identity with an `ssh-ed25519` host key, the
data was encrypted with `aes128-gcm@openssh.com`, and the operator signed in with an Ed25519 key
from their SSH agent. A post-quantum key exchange protects recorded traffic from later
decryption; it does not make the Ed25519 signatures post-quantum.

**Software** (upstream sets it).

- Client: OpenSSH_10.5p1 with LibreSSL 3.3.6, as shipped with macOS.
- Server: OpenSSH_10.2p1 Ubuntu-2ubuntu3.8 with OpenSSL 3.5.5, on Ubuntu 26.04.1 LTS. The
  server lists `mlkem768x25519-sha256` first among its key exchanges.

**When it runs.** Each time the operator logs in to a server.

**Keys** (upstream sets it). The server's host keys are in `/etc/ssh/ssh_host_*_key`; the
distribution's `openssh-server` package creates them. The operator's own keys and their
`known_hosts` file are on the operator's computer. The operator or the distribution replaces
these keys. Zeatend does not read, write or check any of them.

**Other side.** Any SSH client the operator chooses. We tested the macOS client only. It offers
`ecdh-sha2-nistp256` before `mlkem768x25519-sha256`, which is why the default session was
classical even though both sides support the hybrid.

**Open questions.**

- Should Zeatend's docs tell operators to put
  `KexAlgorithms mlkem768x25519-sha256` first in their `ssh_config`?
- Zeatend's README still says it manages hosts "over SSH". It runs on the host, so the README
  should say that instead.

## Secrets and backups

**In short.** Every private key Zeabur uses is in a Kubernetes Secret, so whoever reads the cluster's
database, or a backup of it, has the keys. Three things decide if a copy can be read: how the
cluster encrypts Secrets on disk, how each backup is encrypted, and whether someone kept the
backup's own key outside the cluster. Nothing here uses public-key encryption, so a quantum
computer does not break the stored data the way it breaks RSA or elliptic curves. The steps below
come from the sources; a restore across a changed key is not rehearsed yet
([#2167](https://github.com/zeabur-oss/zeabur/issues/2167)).

### Secrets on disk, by install type

| Install | Encryption of Secrets in the cluster's database | Who holds the key |
|---|---|---|
| Zeatend | AES-CBC, turned on by Zeatend ([below](#zeatend-kubernetes-secrets-stored-on-k3s-servers)) | A file on each server |
| Your own K3s | None, unless the server starts with `--secrets-encryption`; then AES-CBC by default ([K3s](https://github.com/k3s-io/docs/blob/b152b7d253f1fa1e65de7d2d015ede39ba40b3c2/docs/security/secrets-encryption.md)) | A file on each server |
| RKE2 | AES-CBC, on by default ([RKE2](https://github.com/rancher/rke2-docs/blob/bde71fe98077945a1f6b172f0a9ee408f1c3630a/docs/security/secrets_encryption.md)) | A file on each server |
| kubeadm and others | None, unless the operator configures it ([Kubernetes](https://github.com/kubernetes/website/blob/7420e6bb42351bac86b577b41cf0aa54e28a4e1a/content/en/docs/tasks/administer-cluster/encrypt-data.md)) | The operator |
| Amazon EKS 1.28 or later | Envelope encryption with AWS KMS, on by default ([EKS](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html)) | AWS |

Upstream sets all of these except Zeatend's. Zeabur does not check the setting of a cluster that it
did not install.

### Keys that Zeabur keeps in Secrets

| Secret | What the key does | If the key is lost or changes |
|---|---|---|
| `zeabur-identity-signing-keys` | Signs sign-in tokens: ES256 and RS256 private keys. The format has a version, and a server refuses a version or an algorithm it does not know ([store.rs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-keys/src/store.rs#L10-L28)). | People sign in again. Accounts and passkeys stay. |
| `zeabur-identity-password-key` | Four keys are derived from it: one is mixed into each password hash (PBKDF2, 600,000 rounds), one seals authenticator secrets with AES-256-GCM-SIV, one protects recovery codes, one signs a cookie ([password.rs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-signin/src/password.rs#L181-L193)). | No password, authenticator code or recovery code works. There is no way to change the key and keep them. Passkeys stay. |
| `zeabur-identity-internal-ca` | Signs the certificate that kube-apiserver checks. | The steps for a new CA are in [Identity's docs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/docs/operations/backup-restore.mdx#L473). |
| Zeabur's plan key (`planKey` in the chart) | Seals the Secret values a reviewed change carries, for 10 minutes, with AES-256-GCM ([sealing.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-api/src/sealing.rs#L1-L24)). | Changes under review must be reviewed again. |
| Zeabur's client secret (`issuer.clientSecret`) | Identifies Zeabur to Identity, which stores only its SHA-256 hash ([identity-client.yaml](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/deploy/chart/zeabur/templates/identity-client.yaml#L1-L30)). | Nobody can sign in to Zeabur until both sides match. |
| `velero-backup-key` | Encrypts each Velero object in the bucket ([below](#velero-backups)). | Backups made with the old key cannot be read. |
| `<claim>-backup` | Encrypts a volume's restic repository ([below](#volume-backups-with-k8up)). | The volume's backups cannot be read. |
| Builder: a model's API key, webhook secrets | Builder does not make or encrypt them. A `Build` names a Secret in its own namespace ([cluster_builder.rs](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/crates/zeabur-builder-api/src/cluster_builder.rs#L236-L240)). Webhooks use HMAC-SHA256 ([webhook.rs](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/crates/zeabur-builder/src/webhook.rs#L12-L21)). | Replace the Secret, and the webhook's secret at the Git host. |

Some keys are never stored. Identity seals unfinished sign-ins with an AES-256-GCM-SIV key that
exists only in the process ([serve.rs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity/src/serve.rs#L344)), and Zeabur does
the same for its sign-in cookie with AES-256-GCM ([main.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur/src/main.rs#L176)).
A restart ends the sign-ins that are under way and nothing else.

### Velero backups

**What it protects.** Every object of a project, Secrets included. Velero writes them to the bucket
as they are, so a TLS private key or a database password is in the backup. A backup that includes
the namespaces of Identity, Zeabur and Velero has every key in the table above, its own key too.

**Algorithm.** The S3 server encrypts each object with a key that Velero sends (SSE-C, 32 bytes).
Zeabur makes 24 random bytes and writes them as 32 characters of base64url, so the key has 192 bits
of randomness ([backups.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-api/src/cluster/backups.rs#L1307-L1315),
[component.yaml](https://github.com/zeabur-oss/catalog/blob/a7056234db21d12b9ae2ee42931d62db2caafd71/components/velero/component.yaml#L42-L50)).

**Keys.** Velero sends the key with every request, so the S3 server sees it, and the endpoint must
use HTTPS. The copy in the cluster is lost with the cluster: keep one outside
([docs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/docs/cluster/backups.mdx#L222-L234)).

**Volume files.** The Velero that Zeabur Catalog installs does not copy them, since it runs without
the node agent ([component.yaml](https://github.com/zeabur-oss/catalog/blob/a7056234db21d12b9ae2ee42931d62db2caafd71/components/velero/component.yaml)). When an operator adds the node agent, Kopia encrypts the
files with AES256-GCM-HMAC-SHA256
([common.go](https://github.com/vmware-tanzu/velero/blob/v1.18.2/pkg/repository/udmrepo/kopialib/backend/common.go#L55)). Its password is in
`velero-repo-credentials`. If that Secret does not exist, Velero makes it with the public password
`static-passw0rd` ([keys.go](https://github.com/vmware-tanzu/velero/blob/v1.18.2/pkg/repository/keys/keys.go#L32-L64)), so create the Secret first.

### Volume backups with K8up

K8up copies a volume with restic, which encrypts with AES-256 in counter mode and Poly1305-AES
([design](https://github.com/restic/restic/blob/v0.20.0/doc/design.rst)). Zeabur makes the password
from 16 random bytes when the backup is set up, and keeps it in the project
([volume_backups.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-api/src/projects/volume_backups.rs#L245-L253)). Deleting the
project deletes the password, and the page that deletes a project says so
([project-deletion.tsx](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/web/src/components/plan/project-deletion.tsx#L115)).

### Database backups

CloudNativePG writes its files to the bucket without encryption
([docs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/docs/deploy/databases.mdx#L100)). They hold the rows and no Secret values. Use a bucket
with server-side encryption.

### Restore after a key changed

1. **Restore the cluster's database first, when you have it.** It brings back every Secret as it was,
   together with the data those keys protect. You need the server token and the encryption file or
   token from the same time.
2. **Identity.** A restored database brings back old signing keys. kube-apiserver may refuse new
   tokens for up to five minutes, until it reads the published keys again. This was observed with
   changed keys, not with a restored backup
   ([rehearsal](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/docs/internal/signing-rehearsal.md)). Delete old
   sessions, as [Identity's docs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/docs/operations/backup-restore.mdx#L273) say.
3. **Velero.** Before you install Velero in the new cluster, create `velero-backup-key` with the key
   that the backups were made with. If the key was changed, older backups need the old one: make a
   second backup location that names a Secret with the old key.
4. **Volumes.** Create the `<claim>-backup` Secret with the old password before you restore.

**Changing a key does not encrypt old copies again.** Keep the old key until the last backup made
with it expires. To encrypt sooner, make a new backup and delete the old ones.

**Open questions.** How the MongoDB, MySQL and MariaDB operators encrypt their backups is not
listed. We did not check how the Zeabur plan key and client secret behave when only one of the two
Secrets is restored.

### Zeatend: Kubernetes Secrets stored on K3s servers

**In short.** On a cluster that Zeatend installs, K3s encrypts every Kubernetes Secret with
AES-CBC before it writes the Secret to disk. Zeatend turns this on; K3s picks the algorithm and
creates the key. The key sits in a file on each server, readable by root. The operator replaces
it with one K3s command and a restart of the other servers; we rehearsed this on a three-server
cluster and it worked. If the key is lost, the Secrets can only come back from a backup that was
taken together with the cluster's token.

**What it protects.** Kubernetes Secrets in the cluster's database: SQLite on a single server,
or etcd when the cluster has several servers. kube-apiserver encrypts each Secret before it
writes it.

**Algorithm.** `aescbc`. K3s writes new Secrets with `aescbc` and can still read Secrets that
were stored unencrypted before encryption was turned on (the `identity` provider).

- We set it: Zeatend sets `secrets-encryption: true` on every K3s server
  ([k3s.rs](https://github.com/zeabur-oss/zeatend/blob/e0c61c34c5f40291e14d051562a672c94dcf03cc/crates/zeatend-plan/src/k3s.rs#L152-L156)).
- Upstream sets it: K3s chooses `aescbc`. AES-CBC is a symmetric cipher, so a quantum computer
  does not break it the way it breaks public-key algorithms, but it is not the AES-256-GCM that
  [#1375](https://github.com/zeabur-oss/zeabur/issues/1375) asks for.
- `zeatend doctor` shows which algorithm currently encrypts new Secrets
  ([doctor.rs](https://github.com/zeabur-oss/zeatend/blob/e0c61c34c5f40291e14d051562a672c94dcf03cc/crates/zeatend/src/doctor.rs#L398-L413)).

**Software** (we saw it). K3s v1.37.2+k3s1, the version that Zeatend installs.

**When it runs.** Every time a Secret is written. When a Secret is read, K3s decrypts it with the
key whose name is stored with it, so Secrets written with an older key still read back.

**Keys** (we saw it). The key is in `/var/lib/rancher/k3s/server/cred/encryption-config.json` on
each server, readable by root only. Anyone with root on a server can read every Secret. The
operator replaces the key with K3s's own command (below); Zeatend never replaces it.

**Other side.** The kube-apiserver of each K3s server. All servers must have the same key file,
or a server cannot read Secrets that another server wrote.

**Open questions.** RKE2 uses the same mechanism with its own paths. We have not rehearsed it on
RKE2.

#### Replacing the key: what we did and what happened

On 2026-12-06 we replaced the key on a cluster of three Ubuntu 26.04 servers, running K3s
v1.37.2+k3s1 on etcd, installed by Zeatend ([zeabur-oss/zeatend#184](https://github.com/zeabur-oss/zeatend/issues/184)):

1. On the first server, `sudo k3s secrets-encrypt rotate-keys` said that the keys were rotated
   and that every Secret was encrypted again. The new key was named
   `aescbckey-2026-12-06T21:51:36+08:00` and was put first, before the `identity` provider.
2. `sudo k3s secrets-encrypt status` then said the servers' key files did not match. We
   restarted K3s on each of the other servers, one at a time, with `sudo systemctl restart k3s`.
   After that, the command said `All hashes match`. (Each node keeps the hash of its key file in
   the annotation `k3s.io/encryption-config-hash`.)
3. Secrets that were written before the change still read back, and `zeatend doctor` still
   showed `aescbc`.

#### If a server loses its key

A server that lost only `encryption-config.json`, with the cluster's database and token intact,
gets the file back when K3s starts: the file is part of K3s's bootstrap data in the database, and
K3s writes a missing bootstrap file from there
([bootstrap.go](https://github.com/k3s-io/k3s/blob/v1.37.2%2Bk3s1/pkg/cluster/bootstrap.go#L242-L265),
[types.go](https://github.com/k3s-io/k3s/blob/v1.37.2%2Bk3s1/pkg/daemons/config/types.go#L301-L315)).
Restart K3s on that server; restore nothing.

When the database itself is lost or damaged, restore it from a backup. This rolls the cluster back
to the backup. A backup is useless without the cluster's token,
`/var/lib/rancher/k3s/server/token`, from the same time; Zeatend's docs already say this
([maintain.mdx](https://github.com/zeabur-oss/zeatend/blob/e0c61c34c5f40291e14d051562a672c94dcf03cc/docs/operations/maintain.mdx#L110-L121)).

- With etcd: take a snapshot from `/var/lib/rancher/k3s/server/db/snapshots/` and run
  `k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>` on one server.
- With SQLite (one server): stop K3s and put back the folder `/var/lib/rancher/k3s/server/db/`.

We have not rehearsed these steps.

## Signing and provenance

A SHA-256 digest says that a file or image is the expected one; a signature says who made it. Both
appear below, and each entry says which one is checked. The entries describe Zeabur's own release,
v0.3.15. Identity, Builder and Zeatend use the same shared release command, but we did not check
their release files here.

### Release files, images and the chart: cosign

**In short.** The release workflow signs `SHA256SUMS`, the images and the chart without a key of
our own. Sigstore gives the run a certificate for ten minutes, and the certificate names the
workflow and the tag. There is no key to rotate or lose. The signatures are ECDSA, which is not
post-quantum; Sigstore has to change that.

**What it protects.** That a file, image or chart came from our release workflow at that tag. The
signature on `SHA256SUMS` covers every other release file through its SHA-256.

**Algorithm** (upstream sets it; we saw it, 2026-12-25). The run signs a SHA-256 digest with a
one-time ECDSA P-256 key. Sigstore's intermediate CA signs the certificate with ECDSA and SHA-384.

**Software** (we set it). cosign 3.1.6, called by the shared
[release command](https://github.com/zeabur-oss/.github/blob/04f6352ae505034516bbe14e08f1727367a897ec/release/index.ts#L291-L337). It writes to the Rekor v2 log and adds a
timestamp from Sigstore
([signing config](https://github.com/zeabur-oss/.github/blob/04f6352ae505034516bbe14e08f1727367a897ec/release/index.ts#L22-L34)).

**When it runs.** Once for each release. The `verify` job then checks every signature from the
draft before the release becomes public
([verifyAssets](https://github.com/zeabur-oss/.github/blob/04f6352ae505034516bbe14e08f1727367a897ec/release/index.ts#L428-L444)).

**Keys** (upstream sets it). The one-time key is gone after the run. The trust roots are
Sigstore's; cosign fetches them and Sigstore replaces them. What we control is the identity that
may sign: `release.yml` in this repository, at a `v*` tag.

**Other side.** Whoever follows [Release files and verification](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/docs/reference/releases.mdx),
and our Homebrew job, which checks the signature before it writes the formula
([homebrew.ts](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/scripts/homebrew.ts#L160)). Installing the chart does not check a signature: the
chart names the images by digest, and Helm checks nothing about the chart itself.

**Open questions.** Should an installation check the signature of the chart or the images?

#### Replacing the signer: what happened

We have already changed the signer once. Releases up to v0.2.0 were signed by the shared workflow
in `zeabur-oss/.github`; later ones are signed by this repository's own `release.yml`. The
documented command accepts both. On 2026-12-25 we ran it with cosign 3.1.3:

| Release | Signer we accept | Result |
| --- | --- | --- |
| v0.1.1, v0.2.0 | either workflow, as documented | verifies |
| v0.1.1, v0.2.0 | only this repository's workflow | rejected |
| v0.3.0, v0.3.15 | either workflow, as documented | verifies |
| v0.3.0, v0.3.15 | only this repository's workflow | verifies |
| v0.3.15 | the release workflow of `zeabur-oss/builder` | rejected |
| v0.3.15 | as documented, but for tag v0.3.14 | rejected |
| v0.3.15, one character changed in `SHA256SUMS` | as documented | rejected |

The server image of v0.3.15 also verifies, and is rejected for the workflow of `zeabur-oss/builder`.
So an old release stays verifiable after its certificate has expired, as long as the documented
command keeps the old signer in its list.

### Release files, images and the chart: GitHub attestations

**In short.** GitHub records which workflow, commit and tag built each file. It uses Sigstore too,
so its strengths and limits are the same as above.

**What it protects.** The link from a file's SHA-256 to the build that made it.

**Algorithm** (upstream sets it). GitHub says that
[public repositories use the Sigstore public instance](https://docs.github.com/en/actions/concepts/security/artifact-attestations).
The certificate of v0.3.15's `zeaburctl` for macOS comes from the same Sigstore CA as above.

**Software** (we set it). `actions/attest` v4.2.2
([release.yml](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/.github/workflows/release.yml#L487)).

**When it runs.** Once for each release, after the images are pushed and after `SHA256SUMS` is
written.

**Keys** (upstream sets it). As above. GitHub keeps the attestation, and `gh` looks it up by the
file's SHA-256.

**Other side.** `gh attestation verify`. On 2026-12-25 it accepted v0.3.15's `zeaburctl` for macOS,
rejected it for the workflow of `zeabur-oss/builder`, and found no attestation for a changed copy.

**Open questions.** None.

### Desktop: the update key

**In short.** Zeabur Desktop installs an update only when it is signed with one Ed25519 key, whose
public half is built into the app. The same key has signed since v0.3.0. Ed25519 is not
post-quantum. If we lose the private key, installed apps cannot update themselves any more.

**What it protects.** That an update comes from us, and that it is the version it claims to be.

**Algorithm** (upstream sets it; we saw it, 2026-12-25). minisign: Ed25519 over a BLAKE2b-512 digest
of the file. A second signature covers a comment with the file name and the version.

**Software.** Signing: `cargo tauri signer sign`
([desktop-release.ts](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/scripts/desktop-release.ts#L123-L155)). Checking: tauri-plugin-updater
2.14.1 with minisign-verify 0.3.0
([Cargo.lock](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/desktop/Cargo.lock#L5149-L5150)). We require the signed version
([tauri.conf.json](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/desktop/tauri.conf.json#L53-L63)), so an old, validly signed file cannot be
offered as a newer one.

**When it runs.** Signing: once for each release. Checking: when a person installs an update.

**Keys** (we set it). The private key and its password are secrets of the GitHub environment
`desktop-updater`, which only `main` and `v*` tags may use. The release guide asks the maintainer who
made the key to keep its file somewhere safe
([releasing.md](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/docs/internal/releasing.md#L243)). The public key, id `C2994A9A6B0BA88C`, is in
`tauri.conf.json`.

**Other side.** Every installed Zeabur Desktop. On 2026-12-25 we checked the macOS updates of v0.3.0
and v0.3.15 with that public key. Both verify. A changed file is rejected, and so is a signature
from another key that copies the key id.

**Open questions.**

- Is there a second copy of the private key, and who can reach it?
- Should we plan a new key before we need one? See below.

#### Moving installed apps to a new key

This follows from the code. We have not rehearsed it.

1. Release a version that contains the new public key, and sign its update with the old key. An
   installed app checks with the key it was built with, so it accepts that version.
2. From the next release on, sign with the new key.

An app offers only the newest release of its channel
([update.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/desktop/src/update.rs#L42-L58)). Someone who skipped the version from step 1 is
therefore offered an update signed with the new key, and their app refuses it. They must download
Zeabur Desktop once by hand. The app takes a single public key, so it cannot accept both.

#### If the update key is lost or stolen

- **Lost.** No installed app can update itself. Make a new key, build it into the next release, and
  ask people to download that release by hand. Its checksum, signature and Apple or Microsoft
  signature do not depend on the lost key.
- **Stolen.** The thief also needs our GitHub release to offer an update, because the app reads
  releases only from this repository. Follow the two steps above at once, and tell people to
  update.

### macOS: Developer ID and notarization

**In short.** macOS checks that `zeaburctl` and Zeabur Desktop are signed with our Developer ID and
that Apple has scanned them. Apple owns the trust root and chooses the algorithm, which is RSA and
not post-quantum.

**What it protects.** That macOS opens the program without a warning, and that nobody changed it.

**Algorithm** (upstream sets it; we saw it on Desktop v0.3.15). RSA-2048 with SHA-256, for our
certificate and for Apple's Developer ID CA.

**Software** (we set it). Apple's `codesign`, `notarytool` and `stapler`
([package-desktop.sh](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/scripts/package-desktop.sh#L107-L136)).

**When it runs.** Signing: once for each release. Checking: when macOS first opens the program.

**Keys** (we set it). The certificate with its private key, and an App Store Connect API key, are
secrets of the GitHub environment `apple-signing`. The certificate is valid until 2027-12-07.
A maintainer makes the next one with Apple and replaces the secret.

**Other side.** macOS. On 2026-12-25 it accepted Desktop v0.3.15 as "Notarized Developer ID". Apple
says that an app signed while the certificate was valid
[still runs after it expires, but not after it is revoked](https://developer.apple.com/support/developer-id/).

**Open questions.** None.

### Windows: Azure Artifact Signing

**In short.** Windows checks that our programs are signed by us. Microsoft holds the private key and
gives us a new certificate every day, so we have no key to keep. The algorithm is RSA, which is not
post-quantum.

**What it protects.** That Windows shows us as the publisher, and that nobody changed the program.

**Algorithm** (upstream sets it; we saw it on `zeaburctl` v0.3.15). Our certificate has an RSA-3072
key and is signed with RSA and SHA-384. We ask for SHA-256 file and timestamp digests
([azure-signtool.sh](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/scripts/azure-signtool.sh#L35-L37)).

**Software** (we set it). Microsoft's SignTool with the Artifact Signing plug-in 1.0.151, pinned by
its SHA-256.

**When it runs.** Signing: once for each release. Checking: when Windows runs the program.

**Keys** (upstream sets it). The private key stays with Microsoft. The release signs in to Azure as
the GitHub environment `windows-signing`, with no stored password. Microsoft renews the certificate
daily, and each one is
[valid for 72 hours](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-certificate-management).
A Microsoft timestamp shows that the file was signed inside that time.

**Other side.** Windows. The release checks the signature of `zeaburctl` on Windows before it is
published ([release-verify-windows.sh](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/scripts/release-verify-windows.sh)). For this page we read
the certificate on macOS and matched the file's digest; we did not ask Windows.

**Open questions.** None.

### Install commands: checksums only

**In short.** Two ways to install compare a SHA-256 and check no signature themselves.

- The [one-command install](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/docs/install/one-command.mdx#L45-L51) downloads `zeabur-identityctl`
  and its `SHA256SUMS` from the same release. That finds a broken download, but not a release that
  someone replaced. The page says so.
- Homebrew compares the SHA-256 in our formula. Our release job wrote it there after checking the
  signature on `SHA256SUMS`.

### Builder: the GitHub App's JWT

**In short.** To act as the cluster's GitHub App, the Builder controller signs a short JWT with
the App's RSA key, then trades it for an installation token for one repository. GitHub accepts
only RS256 here, so the algorithm is GitHub's choice. RSA is not post-quantum; only GitHub can
change that.

The controller signs it in
[github.rs](https://github.com/zeabur-oss/builder/blob/f6d1bb772841be8b5a7eff5d4e9c94afbe677b85/crates/zeabur-builder/src/github.rs#L185-L205).

**What it protects.** That the token request comes from the App.

**Algorithm** (upstream sets it). RS256 (`RSA_PKCS1_SHA256`). We set the lifetime: `iat` 60
seconds back, `exp` 9 minutes ahead.

**Software** (we set it). aws-lc-rs 1.18 (`RsaKeyPair`).

**When it runs.** Before each installation token request. A token lasts one hour.

**Keys** (we set it). The App's PEM private key, in a Secret in the controller's namespace. The
cluster administrator makes a new key in the App's settings on GitHub (GitHub allows two at
once), puts it in the Secret, then deletes the old key on GitHub.

**Other side.** api.github.com.

**Open questions.** None.

## Dependencies

**In short.** Every Rust program we ship uses rustls for TLS and aws-lc-rs for the cryptography
under it. At these versions rustls offers the post-quantum hybrid `X25519MLKEM768` first, on every
connection it opens or accepts. Two libraries bring cryptography of their own: the SSH client in
Zeabur Builder and the passkey library in Zeabur Identity.
Builder v0.3.10 lost the post-quantum SSH key exchange when russh changed its features
([zeabur-oss/builder#396](https://github.com/zeabur-oss/builder/issues/396)).

**Evidence.** We read the versions and features with `cargo tree --locked -e normal`, at the released
commits below, on 2026-12-25: every program for Linux on x86-64, and `zeaburctl` and Desktop also for
macOS on Arm and Windows on x86-64. Linux on Arm uses the same lock files; we did not read its tree. A
lock file is something we set: a release builds with `--locked`. We did not open the published files
or watch a connection here.

| Repository | Release | Lock file |
|---|---|---|
| zeabur | v0.3.15 | [Cargo.lock](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/Cargo.lock), [desktop/Cargo.lock](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/desktop/Cargo.lock) |
| identity | v0.3.16 | [Cargo.lock](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/Cargo.lock) |
| builder | v0.3.10 | [Cargo.lock](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/Cargo.lock) |
| zeatend | v0.2.1 | [Cargo.lock](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/Cargo.lock) |

### Programs

We set the features in each workspace manifest
([zeabur](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/Cargo.toml#L133),
[identity](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/Cargo.toml#L74),
[builder](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/Cargo.toml#L76-L79),
[zeatend](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/Cargo.toml#L35)). In every program with
rustls, its features include `aws_lc_rs`, `std` and `tls12`, so TLS 1.2 is still accepted. The
aws-lc-rs features always include `aws-lc-sys`, the C library that is compiled in.

| Program | rustls | aws-lc-rs | russh | Trusted certificates for the internet |
|---|---|---|---|---|
| `zeabur` (server) | [0.23.48](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/Cargo.lock#L2558) | [1.19.0](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/Cargo.lock#L235) | none | System store, through [rustls-platform-verifier](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-http/src/lib.rs#L261) 0.7.1 |
| `zeabur-proxy` | 0.23.48 | 1.19.0 | none | None in its image. It reaches only the cluster. |
| `zeaburctl` (Linux, macOS, Windows) | 0.23.48 | 1.19.0 | none | The operating system's store, through rustls-platform-verifier |
| Zeabur Desktop (Linux, macOS, Windows) | [0.23.48](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/desktop/Cargo.lock#L4104) | [1.19.0](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/desktop/Cargo.lock#L303) | none | The operating system's store, through rustls-platform-verifier |
| `zeabur-identity` (server) | [0.23.49](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/Cargo.lock#L3016) | [1.20.0](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/Cargo.lock#L291) | none | System bundle, through [rustls-native-certs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identity-tls/src/trust.rs#L27) 0.8.5 |
| `zeabur-identityctl` | 0.23.49 | 1.20.0 | none | It reaches the cluster through [kube-rs](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/crates/zeabur-identityctl/src/main.rs#L129), which takes the CA from the kubeconfig |
| `zeabur-builder` (controller) | [0.23.49](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/Cargo.lock#L2493) | [1.20.0](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/Cargo.lock#L201) | [0.66.1](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/Cargo.lock#L2395), feature `aws-lc-rs` only | System bundle, through [rustls-native-certs](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/crates/zeabur-builder/src/remote.rs#L115), plus a source's own CA |
| `zeabur-builder-job` | 0.23.49 | 1.20.0 | none | System bundle, through [rustls-native-certs](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/crates/zeabur-builder-job/src/registry.rs#L144), plus the registry's own CA |
| `zeabur-builder-agent` | 0.23.49 | 1.20.0 | none | System bundle, through [rustls-native-certs](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/crates/zeabur-builder-agent/src/http.rs#L80) |
| `zeabur-builder-actions` | none | none | none | None. Its only cryptography is SHA-256 from `sha2`. |
| `zeatend` | [0.23.48](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/Cargo.lock#L1555) | [1.19.0](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/Cargo.lock#L62) | none | The server's store, through reqwest and rustls-platform-verifier. A registry mirror [can add a CA](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/crates/zeatend-host/src/download.rs#L107-L123). |

**Key exchange that rustls offers** (upstream sets it). We take aws-lc-rs's defaults. Up to 0.23.46
the hybrid came last unless `prefer-post-quantum` was on
([0.23.46](https://docs.rs/crate/rustls/0.23.46/source/src/crypto/aws_lc_rs/mod.rs)). In 0.23.48 and
0.23.49 the order is `X25519MLKEM768`, `secp384r1`, `X25519`, `secp256r1`
([0.23.48](https://docs.rs/crate/rustls/0.23.48/source/src/crypto/aws_lc_rs/mod.rs)), and that
feature has no effect any more
([documentation](https://docs.rs/crate/rustls/0.23.48/source/src/lib.rs)). The other side still
chooses. What each connection agrees on belongs to
[#1386](https://github.com/zeabur-oss/zeabur/issues/1386).

**Cryptography outside aws-lc-rs** (upstream sets it, except bcrypt, which we chose).

| Program | Library | What brings it in |
|---|---|---|
| `zeabur-builder` | `curve25519-dalek` 5.1.0 and `ed25519-dalek` 3.0.0 | russh. No ML-KEM and no ECDSA library is in the tree. |
| `zeabur-identity` | `p256`, `p384`, `p521`, `rsa`, `aes-gcm`, `aes-kw`, `argon2`, `md5`, `sha1`, `x509-cert` | [crypto-glue](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/Cargo.lock#L766) 0.2.3, for the passkey library webauthn-rs-core 0.6.3. Being in the tree does not mean that Identity uses each one. |
| `zeabur`, `zeaburctl`, Desktop | `bcrypt` 0.19.3 | [Basic-auth passwords](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-plan/src/access.rs#L679), in the format that Traefik reads |
| `zeabur`, `zeaburctl`, Desktop | `sha1`, `md-5` | WebSocket handshakes (tungstenite, axum) and the S3 client (rusty-s3). Neither is a signature. |
| Desktop | `minisign-verify` 0.3.0 | Checks an update before it is installed. See [Desktop: the update key](#desktop-the-update-key). |

`ring`, OpenSSL, `native-tls` and `webpki-roots` are refused by `cargo deny` in all four repositories
([zeabur](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/deny.toml#L53-L58),
[identity](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/deny.toml#L36-L42),
[builder](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/deny.toml#L36-L41),
[zeatend](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/deny.toml#L44-L49)).

### Images

| Image | Base | Trusted certificates |
|---|---|---|
| `zeabur` | [`scratch`](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/Containerfile#L1-L11) | Mozilla's bundle from Nixpkgs, `cacert` 3.131.1, copied at build time |
| `zeabur-proxy` | [`scratch`](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/Containerfile.proxy#L1-L7) | None |
| `identity` | [`scratch`](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/Containerfile#L1-L10) | Mozilla's bundle from Nixpkgs, `cacert` 3.131.1 |
| `builder` | [`scratch`](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/images/controller/Containerfile#L1-L7) | Mozilla's bundle from Nixpkgs, `cacert` 3.131.1 |
| `builder-job` | [`moby/buildkit` v0.34.2](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/images/job/Containerfile#L5-L12) | The base image's. It also brings curl, git and OpenSSH, described under [TLS](#tls) and [SSH](#ssh). |
| `builder-railpack` | [Alpine 3.24.3 with Railpack v0.43.0](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/images/railpack/Containerfile#L4-L17) | The base image's. We have not inspected Railpack's own libraries. |

We set the bundle's version: it comes from the Nixpkgs commit in each `flake.lock`
([zeabur](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/flake.lock),
[identity](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/flake.lock),
[builder](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/flake.lock)). A new bundle reaches a cluster
only with a new image. The two images that Zeabur starts for shells and tools
([settings.rs](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/crates/zeabur-api/src/settings.rs#L234-L238))
are third-party images pinned by digest, and we have not inspected their cryptography.

### Ingress and certificates

Upstream sets the cryptography of both programs: they use Go's standard library. We set the
versions, in Zeabur Catalog. K3s and RKE2 can bring their own Traefik, which this table does not
cover.

| Component | Version in the catalog | Go version in its `go.mod` |
|---|---|---|
| Traefik | [v3.8.1, chart 43.3.0](https://github.com/zeabur-oss/catalog/blob/c9438fe06a70dab6437f71c6c06d4b4c79bbe94d/components/traefik/component.yaml#L89-L99) | [1.27.0, toolchain 1.27.4](https://github.com/traefik/traefik/blob/7f6c396774a2bdd95c708c7fa8e6af1779a4fc7b/go.mod#L3-L5) |
| cert-manager | [v1.22.0](https://github.com/zeabur-oss/catalog/blob/c9438fe06a70dab6437f71c6c06d4b4c79bbe94d/components/cert-manager/component.yaml#L23-L28) | [1.27.4](https://github.com/cert-manager/cert-manager/blob/33474b711d73750e9b912e0a4f5daf22cb9aff4d/go.mod#L3) |

### Release tools

The shared release command signs images, charts and `SHA256SUMS` with cosign, and pushes images with
crane ([index.ts](https://github.com/zeabur-oss/.github/blob/04f6352ae505034516bbe14e08f1727367a897ec/release/index.ts#L291-L337)).
GitHub's `actions/attest` v4.2.2 makes the attestations
([release.yml](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/.github/workflows/release.yml#L487)).
Each repository's `flake.nix` takes both tools from its own Nixpkgs. At the four releases above that
is cosign 3.1.6 and crane 0.22.1
([shared shell](https://github.com/zeabur-oss/.github/blob/04f6352ae505034516bbe14e08f1727367a897ec/flake.nix#L63-L64),
[zeabur](https://github.com/zeabur-oss/zeabur/blob/d46233e4f3ad2f66e084efd0e9fa492bc5372f64/flake.nix#L28-L32),
[identity](https://github.com/zeabur-oss/identity/blob/90d8f34e152d0f64e750ee870aba87edb56d15c3/flake.nix#L13-L14),
[builder](https://github.com/zeabur-oss/builder/blob/13906847e748a83f0da6028914660c6ff582ff44/flake.nix#L13-L14),
[zeatend](https://github.com/zeabur-oss/zeatend/blob/81af8d7679142ec18631a0f2b041873549ba3997/flake.nix#L13-L14)). The algorithms and trust
roots of these signatures are in [Signing and provenance](#signing-and-provenance).

### Open questions

- Which TLS library and certificates does Railpack use in `builder-railpack`?
