---
type: Article
title: How Webex Contact Center Tamed TLS Certificate Revocation Checks at Scale
canonical_url: https://developer.webex.com/blog/tls-certificate-revocation-checks-at-scale
content_type: blog
date: '2026-11-20'
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/blog/tls-certificate-revocation-checks-at-scale)

Webex Contact Center is Cisco's cloud-native contact center platform. Enterprises around the world run their voice, digital, and AI-driven customer interactions on it. The platform spans more than 60 Kubernetes clusters in over 30 virtual datacenters, and it operates under demanding compliance frameworks including PCI DSS, HIPAA, FedRAMP, and SOC 2.

Each of those frameworks expects systems never to trust a revoked certificate. That is easy to write down and hard to meet on a platform where a few hundred milliseconds of delay is audible on a live call.

### Why revocation checking hurt

Before this project, every application checked revocation on its own, and it cost us in four ways.

**Latency.** OCSP queries cross the public internet to the certificate authority. We saw them add anywhere from a few hundred milliseconds to as much as 10 seconds to calls customers were waiting on.

**Availability.** OCSP responders belong to certificate authorities. When one went down, the applications waiting on it went down too.

**CRL size.** Certificate Revocation Lists, the usual fallback, can run to several megabytes, which is too large to download in the middle of a TLS handshake.

**Inconsistency.** Each team picked its own library, timeouts, and failure behavior, which left a security posture that was uneven and hard to show an auditor.

The TLS Certificate Revocation Inspector fixes all four. It moves revocation checking out of applications and into one shared service with one policy, layered caching, explicit failure rules, and a record of every decision.

### Design principles

**Revocation is an infrastructure problem.** Applications carry no revocation code. Outbound TLS traffic through the mesh gets the same policy, the same caches, and the same audit trail.

**Cheap checks first.** Policy and cache lookups happen locally. The service contacts a certificate authority only when nothing usable is cached.

**Fail-open is a policy decision.** An unreachable revocation source must never take customer traffic down with it. When no source gives an answer, the connection is allowed, and that decision is counted, logged, and alertable.

**Keep the decision path short.** Workload lookups and metrics recording run in the background, after the answer has been returned.

### How a decision gets made

![Validation decision cascade: local answers first, network lookups only on a cache miss](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt75ed8b9572bae1c8/6b00b3e298922a2aec13d549/tls-revocation-decision-cascade-v2.png)

Each check stops at the first definitive answer:

1. **Domain policy.** Validate the destination name, deny anything on the block list, and allow trusted internal destinations.
2. **Remembered denials.** If the destination was recently denied for chaining to a distrusted certificate authority, deny it again without another lookup.
3. **Recent failures.** If every revocation source for this destination failed a short while ago, allow by policy instead of waiting on the same unreachable servers.
4. **Certificate chain.** Use the cached chain if there is one, and fetch it otherwise.
5. **Distrusted CAs.** Check every certificate in the chain against a list of CAs with compromised keys, and deny on a match.
6. **Stapled OCSP.** Verify an OCSP response the server sent along with its certificate.
7. **Direct OCSP.** Use a cached OCSP answer, or ask the CA's responder.
8. **CRL.** As a last resort, check the CA's revocation list, from cache or by download.

Most requests end at a policy check or a cached answer, with no network call, and anything fetched from the network is cached for the next request. Typical decisions take under 10 milliseconds, against the hundreds of milliseconds (sometimes 10 seconds or more) that per-application checks used to cost.

#### Why stapling alone isn't enough

A stapled OCSP response is the best signal because it needs no extra network call. Only a minority of servers staple, though, and the industry is moving away from live OCSP: Let's Encrypt has shut down its OCSP service, and major browsers have moved toward CRL-based approaches. The inspector prefers stapled responses and falls back to direct OCSP and then CRLs.

Many enterprise CAs, including HydrantID and GlobalSign, sign OCSP responses with a delegated responder certificate. The inspector accepts one only when the issuing CA signed it, it is authorized to sign OCSP responses, and it is within its validity period. Destinations behind these CAs keep the fast path, and a responder that fails any of those tests isn't trusted.

### When a certificate authority's own keys are compromised

Revocation checking assumes the certificate authority itself can be trusted. In October 2026, [Cisco Talos reported](https://blog.talosintelligence.com/compromised-intermediate-certificates/) that this assumption had failed for eight intermediate CAs operated by eMudhra. A flaw in a 2025 key-generation ceremony gave those CAs weak private keys that were trivial to recover. Anyone holding one could issue certificates for any website. The intermediates chained to eMudhra's emSign root and were also cross-signed by Sectigo's widely trusted "AAA Certificate Services" root, so a client that trusted either path could accept such a certificate unless the intermediate's constraints or the client's own protections stopped it. Browser vendors blocked the keys and eMudhra revoked the compromised certificates, but Talos noted that proxies, gateways, and other software with their own trust stores and validation paths needed their own fixes.

Checking the server's certificate doesn't close this hole. An attacker with an intermediate's private key can issue a server certificate that appears on no revocation list and sign "good" OCSP answers for it, because that intermediate is the authority being asked. Revoking the intermediate itself is a separate step taken by the CA above it, and it protects only clients that check the intermediate's status on every path where it appears, including each cross-signed copy. The more direct defense is to stop trusting the key, and the inspector now does that.

**Matching by key.** A cross-signed intermediate is a different certificate carrying the same key, so the inspector identifies a compromised CA by its public key. Renaming, re-issuing, or cross-signing a CA doesn't evade the check, and a look-alike name can't cause a false block. The default list covers all eight eMudhra intermediates, including two code-signing CAs whose keys are just as broken.

**Checking the whole chain.** The inspector checks every certificate the server presents, and also whether any of them was signed by a distrusted key. Leaving the compromised intermediate out of the chain, or padding the chain with extra certificates, doesn't hide it.

**Checking first.** The check runs before any OCSP or CRL lookup, so a forged "good" answer is never consulted. It also runs on cached chains, so a list update takes effect at once.

**Remembering and reporting.** A denial is remembered for several hours, so retries and slow servers can't slip through later. Each one is logged as a security event with the destination, the matching CA, and the calling workload where it can be identified, and it raises an alert.

**Updating live.** Security teams can change the list without a restart. Running instances pick up the change in about 30 seconds and discard cached "allow by policy" decisions, so every destination is re-evaluated.

#### Not trusting look-alike certificates

The same work tightened how the inspector decides what to believe:

- A certificate counts as the issuer only if it actually signed the server's certificate. Carrying the issuer's name isn't enough.
- OCSP answers must come from the verified issuer or an authorized delegated responder. Cached answers are bound to the issuing CA's key, so one CA's answer can't be replayed for another CA's certificate.
- Certificates the service can't parse raise a security alert and are never parked in the recent-failure cache.
- OCSP and CRL responses are size-limited, so an oversized response can't exhaust the service.

These protections complement the trust-store updates that followed the advisory. They give Webex Contact Center one place to distrust a compromised CA across the mesh, in seconds, without waiting for each product and library to ship a fix.

### Caching

Caching is what lets a central service sit in front of outbound traffic.

| Cache | What it saves |
|-------|---------------|
| Certificate chains | Repeated TLS handshakes to the same destination |
| OCSP responses | Repeated queries to OCSP responders, honoring each response's validity window |
| CRLs | Repeated multi-megabyte downloads |
| Recent failures | Repeated waits on revocation servers that are currently unreachable |
| Recent denials | Repeated lookups for destinations already denied because of a distrusted CA |
| Recent revocations | Repeated lookups for a certificate already found revoked |

A revoked certificate is never written to the cache, and a cached one is dropped as soon as a check finds it revoked. A cached chain only saves the handshake; it still goes through the distrusted-CA and revocation checks every time.

### Running inside the service mesh

![Revocation checking inside the service mesh, with no application changes](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/bltbffd0cf0e17d80e9/6b00b3d16ecc8985c1e937b7/tls-revocation-service-mesh-portal.png)

The inspector implements Envoy's standard external authorization API, so it plugs into an Istio service mesh with no application changes. Before an outbound TLS connection completes, the workload's mesh proxy asks the inspector whether the destination can be trusted. It checks the certificate chain that destination serves, fetching the chain itself when nothing is cached, and the proxy then allows or blocks the connection. These revocation and distrusted-CA checks sit on top of normal certificate validation.

The proxy waits a second or less. If the inspector is slow or unreachable, the connection goes ahead, so the inspector can't become a single point of failure. A check that times out keeps running and caches its result for the next request. Connections where the workload presents a client certificate (mutual TLS) are treated as pre-authenticated and skip the check.

Istio doesn't have to be the only way in. Cilium from Isovalent (now part of Cisco) runs Envoy inside its eBPF-based networking layer, which opens a path to the same check without sidecars. Together with Tetragon, also from Isovalent, that points to a defense-in-depth model we're exploring: Cilium network policy would control which workloads reach which destinations, the inspector would judge the destination's certificate, and Tetragon would keep an independent, kernel-level record of the activity. Any proxy or gateway that supports Envoy-style external authorization can call the inspector the same way.

### Visibility and audit

The inspector publishes Prometheus metrics for every stage of the cascade, including decisions by outcome, latency percentiles, cache hit rates, and fail-open counts by reason. Its alerting rules cover revoked certificates, distrusted CAs, a distrusted-CA list that fails to load, unparseable certificates, high denial and error rates, slow certificate fetches, and failures reaching OCSP and CRL servers.

Each revocation decision is logged with its destination, outcome, and reason, and with the calling workload where it can be identified. For a platform that answers to PCI DSS, HIPAA, FedRAMP, and SOC 2, that gives auditors a revocation control they can examine on their own, with evidence produced continuously.

### Lessons from production

**Plan for bursts.** A mesh configuration change once sent far more connections to the inspector than usual, and it ran out of operating system threads. Hot data now lives in memory, concurrent checks for the same destination share one lookup, and a cap on in-flight work sheds load gracefully.

**Design metrics for the fleet.** Per-destination and per-pod metric labels looked fine inside one cluster. Across more than 60 clusters, the number of time series caused scrape failures and false alerts, so that detail now lives in structured logs.

**Healthy isn't the same as working.** A routine mesh upgrade stopped the proxies from passing the destination name to the inspector, and with no name to check, connections went through unchecked. Nothing errored and every health check stayed green. We caught it by comparing authorization request volume across clusters before and after the upgrade, and fixed it with a narrowly scoped mesh configuration change.

### The bottom line

Compliance and performance are often treated as a trade, and certificate revocation is a common example. Every framework requires it, and the usual implementations bring unpredictable latency, dependence on third-party servers, and uneven enforcement.

Centralizing revocation checking let Webex Contact Center stop making that trade. Outbound TLS traffic through the mesh, across more than 60 clusters, is governed by one policy, with metrics, alerts, and an audit log that records every revocation decision and its reason. Typical decisions finish in under 10 milliseconds, and applications carry no revocation code. Certificate authority outages no longer reach customers, because fail-open is a defined and recorded policy. When a CA's own keys are compromised, as eMudhra's were, one list update distrusts it across the platform within seconds. For a real-time platform held to strict compliance standards, that means we can keep certificates verified and customers connected at the same time.

### About the authors

<p><img src="https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt1d4fe70772f88798/6b00990198922a198413d388/tls-revocation-divyesh-khandeshi-headshot.jpg?width=220" alt="Divyesh Khandeshi headshot" width="180" /></p>

**Divyesh Khandeshi** is a Principal Engineer in Platform Engineering for Webex Contact Center at Cisco. He focuses on building resilient, scalable infrastructure including service mesh, observability, and security systems that operate across 60+ Kubernetes clusters globally, and leads the effort in building a next generation Agentic Platform.

<p><img src="https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt020eab91876ae079/6b00990525e83510cbadf36a/tls-revocation-santosh-kumar-headshot.jpg?width=220" alt="Santosh Kumar headshot" width="180" /></p>

**Santosh Kumar** is a Chief Security Architect at Webex CX, overseeing the security architecture for Webex CX (CPaaS and Contact Center). He is instrumental in driving global compliance standards, including PCI DSS, HIPAA, FedRAMP, and SOC 2.

### Acknowledgements

The authors would like to acknowledge **Naveen Boraiah Puttalingaiah** (Tech Lead - Webex Contact Center Platform) and **Anand Nayak** (Tech Lead - Webex Contact Center Platform) for leading the implementation efforts, and **Ankit Parikh** (Director of Engineering - Webex Contact Center Platform) and **Siddharth Gupta** (Sr. Leader - Webex Contact Center Platform) for their support and help in a speedy rollout.

### References

- S. Kumar, "Centralised Certificate Revocation Validation Framework for Cloud-Native Service Meshes," 2025 2nd International Symposium on Parallel Computing and Distributed Systems (PCDS), Singapore, Singapore, 2025, pp. 1-7, doi: 10.1109/PCDS68697.2025.11415294.
- Cisco Talos, "Compromised eMudhra intermediate certificates," Talos Intelligence Blog, Oct. 21, 2026. [Online]. Available: https://blog.talosintelligence.com/compromised-intermediate-certificates/
