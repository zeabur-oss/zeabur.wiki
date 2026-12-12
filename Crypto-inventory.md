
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

The other TLS connections are not written yet: [#1386](https://github.com/zeabur-oss/zeabur/issues/1386).

### Builder: Git and the GitHub API over HTTPS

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

The other install types (not Zeatend) are not written yet: [#1387](https://github.com/zeabur-oss/zeabur/issues/1387).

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

The other signatures are not written yet: [#1388](https://github.com/zeabur-oss/zeabur/issues/1388).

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

Not written yet: [#1384](https://github.com/zeabur-oss/zeabur/issues/1384).
