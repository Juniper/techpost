# BGP Routing Security Making Routing Information Trustworthy

**Santosh Kolenchery - 2026-12-18**

## Introduction

BGP carries every route on the Internet. It was built on trust. Any network can announce any prefix, and its neighbors will usually believe it. Routing security adds the checks that BGP lacks.  

The strategy is simple: check every received route against records signed by the resource holders, so any network can verify routes from any part of the Internet. A protocol extension inside BGP complements those records. Together, they form three pillars:  

- **Origin validation (ROV)** checks *who* may originate a prefix.
- **Path validation (ASPA)** uses the set of published ASPA records to verify whether the received *AS Path* is valley-free or whether consecutive AS numbers in the AS path are permissible given the relationships specified in the graph.
- **Leak prevention (BGP Roles + OTC)** lets each pair of neighbors confirm their relationship, so BGP itself marks routes and prevents or detects leaks.

This post first makes the case. It describes the problem, the incidents it caused, how the three pillars address them, and how far adoption has come. It then covers what deployment takes: how records are published, what validation costs a router, the challenges operators meet, and our recommendations.  

## Why BGP Needs Trust in Routing Information

A BGP router accepts what its neighbor says. It has no built-in way to check that the neighbor holds a prefix, or that the AS path is real. Two failure modes follow from this.  

Table: BGP failure modes: prefix hijacks and route leaks

| Failure | What happens | Typical cause |
|:-|:-|:-|
| **Prefix hijack** | A network announces address space it does not hold, or a more-specific of it. Traffic goes to the wrong place. | Typo, bad redistribution, or a deliberate attack. |
| **Route leak** | A network passes a route to a neighbor that should never have received it. Traffic detours through a network that cannot carry it. | Missing or wrong export filters, often at a multi-homed customer. |

A **route leak** is defined in [RFC 7908](https://www.rfc-editor.org/rfc/rfc7908). The common case is a customer that learns routes from one provider and announces them to another provider. Commercial relationships say this should never happen. Routes could travel "up" to providers, at most once "across" to a peer, and then only "down" to customers. In other scenarios routes could originate from a provider and travel "down" to its customers with no travel "up", i.e. no advertisements to a provider of the ASes in that "down" path. This is the *valley-free* rule. A leak creates a valley: the path goes down and then up again.  

![Route leak types from RFC 7908, seen from the offending network](images/route-leak-types-from-rfc-7908-seen-from-the-offending-netwo-0e2b3d.png)

*Provider routes leaked to another provider (Type 1), peer routes to another peer (Type 2), provider routes to a peer (Type 3), peer routes to a provider (Type 4), re-origination of a learned prefix (Type 5), and leaks of internal prefixes or more-specifics (Type 6).*

The impact is real. The leaking network attracts traffic it cannot carry. Links congest, packets drop, and services become unreachable for whole regions. A hijack can also be used to intercept traffic or impersonate a service.  

> **Important:** Prefix filters and AS-path filters help, but they only cover direct neighbors. Scripts could automatically derive them from RADB, IRR or other databases. However, these mechanisms do not have the same level of security that RPKI provides: the cryptographic signing that occurs when records are registered in the RPKI database and their cryptographic verification by the RPKI cache server before the records are relayed to routers.

### Well-Known Network Incidents That Justify Routing Security Features

The following table maps well-known incidents to the feature that would have prevented them. Most hijacks were mis-originations that route origin validation would have prevented. Most large outages of recent years were route leaks, which need ASPA or OTC.  

Table: Well-known routing incidents and the feature that would have prevented them

| Year | Incident | Type | What would have helped |
|:-|:-|:-|:-|
| 2024 | A network announced 1.1.1.1/32 (Cloudflare DNS). Networks that enforced ROV dropped it. | Hijack | **ROV worked**: the route was Invalid. Users behind non-validating networks were affected. |
| 2022 | Attackers poisoned IRR records so that provider filters accepted QuickhostUK in the path for Amazon prefixes. They announced Amazon space with Amazon's AS as the fake origin and drained the Celer Bridge. | Forged-path hijack | **ASPA**: ROV saw a valid origin; the path itself was impossible. |
| 2020 | Rostelecom originated more than 8,800 prefixes of Akamai, Cloudflare, Amazon and others. | Mis-origination | **ROV** |
| 2019 | A BGP optimizer at DQE created more-specifics. Its customer Allegheny Technologies leaked them to Verizon. Cloudflare, Amazon and others were affected for hours. | Route leak | **ASPA** and **OTC** for the leak; **ROV** rejected the more-specifics of networks that had ROAs. |
| 2018 | MainOne (Nigeria) leaked Google prefixes to China Telecom. Google traffic was black-holed for over an hour. | Route leak | **ASPA**, **OTC** |
| 2018 | Attackers hijacked Amazon Route 53 address space via eNet (AS10297), redirected MyEtherWallet users and stole cryptocurrency. | Targeted hijack | **ROV** with a tight max length. |
| 2017 | Google leaked routes learned from peers to Verizon. Large parts of Japan lost connectivity for about an hour. | Route leak | **ASPA**, **OTC** |
| 2014 | Indosat originated more than 400,000 prefixes it did not hold. | Mis-origination | **ROV** |
| 2010 | China Telecom originated about 15% of Internet routes for roughly 18 minutes. | Mis-origination | **ROV** |
| 2008 | Pakistan Telecom announced a more-specific of YouTube's prefix. YouTube went dark worldwide for about two hours. | Hijack | **ROV**: wrong origin AS, so Invalid. |

## The Three Pillars of BGP Routing Security

Each feature answers one question about a received route. Together they cover hijacks, forged paths and leaks.  

Table: The three pillars of BGP routing security

| | **ROV** | **ASPA** | **BGP Roles + OTC** |
|:-|:-|:-|:-|
| **Question** | Is this AS allowed to *originate* this prefix? | Does this *AS path* satisfy certain constraints given the set of published relations that specify who buys transit from whom? | Is my peer a customer, and which specific routes should we only send to a customer? |
| **Record or mechanism** | ROA: (prefix, max length -> origin AS) | ASPA: (customer AS -> provider ASes) | Role in the BGP OPEN message and OTC path attribute on specific routes. ([RFC 9234](https://www.rfc-editor.org/rfc/rfc9234)) |
| **Trust source** | Verified and signed records in the RPKI database, published by resource holders | Verified and signed records in the RPKI database, published by resource holders | Configuration by the operator in tandem with their peer ASes |
| **What it stops** | Mis-originations and more-specific hijacks | Route leaks and many forged-path hijacks | Prevents your own leaks; detects leaks made earlier in the path |

### Origin Validation (ROV)

The holder of a prefix publishes a **Route Origin Authorization (ROA)**. It says "AS X may originate this prefix, up to this prefix length." Every router compares received routes with these records:  

- **Valid**: a ROA matches the prefix, the length and the origin AS.
- **Invalid**: a ROA covers the prefix, but the origin AS or the length does not match.
- **Unknown (NotFound)**: no ROA covers the prefix.

ROV checks only the origin AS. A leaked route could have the correct origin, so it may still be deemed **Valid**.  

> Note: Dropping Invalid routes stops most accidental hijacks. Keeping the max length tight also stops more-specific hijacks.

### Path Validation (ASPA)

Each network publishes one signed **Autonomous System Provider Authorization (ASPA)** record that lists its transit providers, for example `AS64496 -> {AS64497, AS64498}`. A router that receives a route walks the AS path from the origin toward its neighbor. Each hop must be a permissible edge, i.e. each AS must really be a provider of the AS before it. Similar to the ROV procedure, the routes are marked as **Valid**, **Unknown** or **Invalid**.  

![Valley-free paths](images/valley-free-paths-6b4b44.png)

*A valid path climbs an up-ramp, crosses at most one peer, and descends a down-ramp. Down, then up again, is a valley: the signature of a leak.*  

ASPA catches many forged-origin attacks, for example if the path was manipulated with the correct origin, but the attacker is not a registered provider of the origin AS. For details on how ASPA prevents route leaks and secures BGP against them, see [Secure BGP with ASPA: Preventing and fixing route leaks](https://community.networking.hpe.com/blogs/anton-elita/2026/07/13/secure-bgp-aspa-preventing-and-fixing-route-leak) by Anton Elita.  

> Note: ASPA cannot verify that the route received with a given *AS Path* actually traversed every AS in the path or that it wasn't tampered with in transit.

### Leak Prevention (BGP Roles and the Only to Customer Attribute)

**BGP Roles** ([RFC 9234](https://www.rfc-editor.org/rfc/rfc9234)) configure the intended relationship between the BGP speakers in two networks into the protocol. Each side of an eBGP session configures its role: *Provider*, *Customer*, *Peer*, *Route Server (RS)* or *RS-Client*.  

The role is announced in the BGP OPEN message. The roles configured on both ends must form a valid pair: Provider with Customer, RS with RS-Client, or Peer with Peer. Otherwise the session is refused with a *Role Mismatch* notification. In *strict mode*, the session is also refused if the neighbor does not announce a role at all.  

With the roles agreed, the router marks and checks routes with the **Only to Customer (OTC)** attribute. OTC is an optional, transitive path attribute that carries an AS number. Once a route has been sent down to a customer or across to a peer, it may from then on go only to customers.  

The router enforces the following rules on every eBGP session with a role. These procedures apply only to IPv4 and IPv6 unicast routes.  

- **Outbound: prevents your own leaks.** Before the router advertises a route to a non-customer (a provider, a peer or a route server), it checks for OTC. A route that carries OTC is not advertised. When the router sends a route down to a customer or across to a peer, it adds OTC with its own AS number, if not already present. Every AS after it can then tell that the route must only travel down-ramp.
- **Inbound: detects leaks made by others.** A route that carries OTC should only arrive from above, i.e. from a provider, and you are its customer. If it arrives from a customer or an RS-Client, someone below you has leaked it, and the route is rejected. If it arrives from a peer, it is accepted only when the OTC value is that peer's own AS, meaning the peer marked the route when sending it across to the local-AS. Any other value means the route was leaked before it reached the peer-AS.
- **Across many hops: OTC stays relevant.** OTC is transitive, so it is carried unchanged from AS to AS, including through autonomous systems that do not support roles. The first role-aware AS sets it, and every later role-aware AS checks it, however many hops away. If a route from a provider, peer or route server does not have OTC, a receiving AS also adds OTC. Protection exists therefore even when some networks do not support roles.

**How OTC differs from route validation.** OTC and ASPA both stop route leaks. They differ in where the trust comes from:  

Table: How OTC differs from route validation

| | **Route validation (ROV, ASPA)** | **OTC (BGP Roles)** |
|:-|:-|:-|
| **Source of trust** | An external, signed database: records that resource holders publish in the RPKI through RIRs such as the RIPE NCC | BGP itself: the attribute is carried in the route and relies on the networks on the path. It depends on operators configuring BGP neighbors with agreed on roles correctly. |
| **Integrity** | Records are signed, so they cannot be changed in transit | An ordinary attribute, so a network that strips it can hide a leak |
| **Impact** | Stops hijacks (ROV), route leaks and forged paths (ASPA) | Route leaks only. |

### Interaction of ASPA and BGP Roles

BGP Roles strengthen the ASPA procedure. When a BGP role is configured on the session ([RFC 9234](https://www.rfc-editor.org/rfc/rfc9234)), ASPA can use it to choose between *upstream* verification, for routes from a customer, a peer or a route server, and *downstream* verification, for routes from a provider. This check effectively tests the path against the local relationship with the neighbor, as described in Section 6.3 of [draft-ietf-sidrops-aspa-verification](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/).  

RFC 9234 discusses cases where complex peering relationships may exist between two peer ASes. As prescribed in the RFC, Junos provides equivalent support by configuring per-prefix policy on a single eBGP session, enabling the operator to set different roles for different sets of routes advertised or received over that session.  

## Adoption: ROV Is Proven, ASPA Is Growing

Route origin validation is mainstream. ASPA is in early adoption on the same infrastructure. BGP Roles and OTC are now arriving in router software.  

![Growth of ROA payloads (VRPs) and ASPA records, quarterly, all five RIR trust anchors](images/growth-of-roa-payloads-vrps-and-aspa-records-quarterly-all-f-625218.png)

*Source: RIPE NCC RPKI archive (ftp.ripe.net/rpki), Nov 2026.*  

- 71.1% of IPv4 routes are Valid, and only 1.6% are Invalid (NIST RPKI Monitor, Nov 2026).
- 65.3% of advertised IPv4 address space is covered by a ROA (APNIC, Nov 2026).

**How fast coverage can increase.** The step in Figure 3 is a coordinated effort in China. In spring 2026, it raised ROA coverage of Chinese IPv4 address space from about 4% to about 80% in roughly three months. APNIC now reports 82.8%. This single program lifted global ROA coverage from around 55% to around 77% on that measure. When a few large holders act, the whole Internet benefits.  

### MANRS and Policy: An Industry Baseline

The [Mutually Agreed Norms for Routing Security (MANRS)](https://manrs.org) initiative turns these practices into commitments. It has about 1,413 participants across its network operator, IXP, CDN and cloud, and equipment vendor programs. The MANRS Observatory reports high readiness for filtering (99%), anti-spoofing (91%) and coordination (92%), and 60% for RPKI. RPKI is the area with the most room to grow.  

> Note: Governments are also paying attention. In 2024 the US White House published a roadmap to improve Internet routing security, and the FCC proposed that large broadband providers report on their BGP security plans. Both focus on RPKI.

## Publishing and Distribution

Route origin validation and AS path validation use the **Resource Public Key Infrastructure (RPKI)** ([RFC 6480](https://www.rfc-editor.org/rfc/rfc6480)) to publish records that assert their ownership of resources. The workflow is as follows.  

![Publish and sign, fetch and validate, deliver and enforce](images/publish-and-sign-fetch-and-validate-deliver-and-enforce-47c3c5.png)

**1. Publish and sign.** The operator publishes ROAs corresponding to the prefixes it owns, or an ASPA record corresponding to its provider relationships by logging on to its RIR portal. Each object is signed with an X.509 certificate that lists the addresses and AS numbers the holder controls ([RFC 3779](https://www.rfc-editor.org/rfc/rfc3779)).  

**2. Fetch and validate.** Relying-party software, often called a *validator* or *cache* (for example Routinator), downloads all repositories over rsync or RRDP. It checks every signature and every certificate chain back to the RIR trust anchors. It discards anything expired, revoked or tampered with. The result is a list of unsigned validated ROA payloads (VRPs) and ASPA records.  

**3. Deliver and enforce.** Routers connect to the caches with the RPKI-to-Router protocol (RPKI-RTR). Version 1 ([RFC 8210](https://www.rfc-editor.org/rfc/rfc8210)) carries ROAs. Version 2 ([draft-ietf-sidrops-8210bis](https://datatracker.ietf.org/doc/draft-ietf-sidrops-8210bis/)) adds ASPA. The cache pushes the validated list and then only the changes. The router stores the records in a validation database and uses them in import policy.  

## Key Adoption Takeaways

To employ these routing features effectively in a real deployment, we focus on the following:  

### Publishing Correct Records

Publishing an incorrect ROA or an incomplete ASPA can affect your own routes in the network. For example, operators must take great care when publishing multiple granular ROAs that match the exact prefix ranges originated, rather than publishing a ROA with a longer *max-length*. This leaves the operator susceptible to partial network hijacks. Similarly, for ASPA records, omitting a provider may result in your own route being considered *Invalid*.  

An ASPA must list the right networks:  

- **Include** every transit provider (for IPv4, IPv6 or both), non-transparent IXP route servers, and standby providers such as DDoS scrubbing services. In cases where multihomed peering towards the same autonomous system (AS) has differing relationships depending on the geography of the remote speakers in the same AS, it is recommended to include the remote AS in the providers list.
- **Exclude** lateral peers, transparent IXP route servers and customers.
- **Tier-1 networks** with no transit providers publish **AS0**, meaning "no providers".

The accounts used to publish records are also critical. In January 2024, an attacker used stolen credentials for Orange Spain's RIPE NCC account and created bogus ROAs. Orange's own routes became Invalid and were dropped, causing a major outage.  

**Recommendation:** Treat RPKI publications like any other production change. Use multi-factor authentication and role-based access on RIR portals, and finally monitor your own prefixes for Invalid state from outside collectors.  

### Getting Neighbor Roles Configurations Right

BGP Roles must match the real relationship on every eBGP session. A wrong role changes what is marked and where routes may go. A link toward a customer with the wrong role limits what the customer receives. A link toward a provider with the wrong role can let routes from other providers or peers leak upward. Because roles are confirmed with the neighbor, most such mistakes are caught when the session comes up. In strict mode, the session also stays down if the neighbor does not announce a role, so strict mode needs coordination.  

The same role also selects the ASPA procedure, upstream or downstream. In Junos, it is set per BGP group with `otc-local-role`. A wrong role therefore breaks both OTC and ASPA on that session.  

**Recommendations:** Configure roles for every external peering session. Turn on strict mode once the neighbor has confirmed support. Use per-prefix policy when subsets of routes require different roles, and apply it to both import and export. If per-prefix policy is used, ensure that this policy is configured prior to ASPA validation policy statements.  

### The Router Cost: It Is Just Policy

The validation procedure for both ROA and ASPA is equivalent to application of import policy.  

- **The check is a policy match.** On the router, ROV and ASPA are terms in the eBGP import policy, just like a prefix list or an AS-path filter that operators already use. A route is looked up when it arrives. ROV is a lookup in a prefix tree. ASPA is a short walk along the AS path with a lookup per hop.
- The real cost is not the check itself. It is the re-evaluation that follows when records change. The following section covers this.
- **The data is small.** Currently, the global RPKI holds about 1.03M unique RPs and ~4,000 ASPA records. Even if we consider that every one of the expected ~100K ASes publishes ASPA records, the full provider graph should consume in the order of tens of megabytes.

```plaintext
policy-statement EBGP-IN {
    term ROV-INVALID {
        from validation-database invalid;
        then reject;
    }
    term ASPA-INVALID {
        from validation-database aspa-invalid;
        then reject;
    }
    term ACCEPT {
        then accept;
    }
}
```

*Example: validation is expressed as ordinary import-policy terms. Exact keywords depend on release.*  

> Note: Only the border routers need to perform origin validation procedures. As per [RFC 8097](https://www.rfc-editor.org/rfc/rfc8097), a non-transitive extended community carrying the validation state can be attached to validated routes and can be examined by devices within the network without having to redo the route validation function.

### The Re-evaluation Cost of Record Churn

When a record changes, the router must re-check the routes it affects. The cost differs a lot between ROV and ASPA.  

Table: Routes affected when a record changes

| Change | Routes affected |
|:-|:-|
| ROA added, removed or changed | Only routes covered by that ROA prefix |
| ASPA added, removed or changed | Every route whose AS path contains that customer AS, anywhere in the path |

A large transit AS appears in a big share of all AS paths. A change to its ASPA can affect hundreds of thousands of routes. The work of a full walk grows with the number of unique AS paths times their length, about seven hops on average.  

An ASBR with a single peer learns ~187K unique AS paths[^1], which increase as the number of peering relations (peer ASes) grows. As ASPA adoption grows and the rate of change increases, optimizing RIB re-evaluation for ASPA churn becomes increasingly important.  

### Phased Deployment

Today most AS paths have no ASPA, and the feature is not widely deployed. During initial rollout, operators may wish to treat ASPA determined Invalid routes as less-preferred routes rather than rejecting them outright, while still rejecting routes that fail origin validation.  

**Recommendation:** The Junos implementation uses import policies to apply route validation and permits ROA and ASPA procedures to be evaluated independently. The following example shows an import policy that sets the local preference on the route during initial rollout phases.  

```plaintext
term ASPA-INVALID {
    from validation-database aspa-invalid;
    then {
        validation-state invalid;
        community add ASPA-INVALID;
        local-preference 50;
        next policy;
    }
}
```

*Example: a phased ASPA rollout in import policy.*  

### Cache Servers at Scale

An RPKI cache server often serves hundreds of routers. If it slows down, restarts, or sends a large burst of changes, every connected router reacts at the same moment. Each router re-evaluates its routes against the new data. The result is a synchronized spike of CPU load across the network, caused by a single server.  

**Recommendation:** Run multiple geographically separated cache servers, and select appropriate *record-lifetime* and *refresh-timer* values based on measured learning times of the RPKI database in their specific deployment scenario.  

### Edge Cases in Path Verification

A few edge cases affect path verification:  

- A route whose AS path contains an `AS_SET` is ASPA **Invalid**. Aggregates that still carry AS_SETs are dropped wherever ASPA is enforced. Audit your own announcements for AS_SET and aggregate without it; AS_SET is deprecated ([RFC 9774](https://www.rfc-editor.org/rfc/rfc9774)).
- Consecutive duplicate AS numbers are compressed before the check, so AS-path prepending is harmless.

### Visibility: Knowing Why a Route Was Dropped

Once Invalid routes are rejected, the first support call is "why is my route gone?" Operators need the reason, not only the state.  

The Junos implementation records an *Invalid* reason on each route entry: `origin-mismatch`, `max-length` or `aspa`. ROV and ASPA have independent match conditions (`aspa-valid`, `aspa-invalid` and `aspa-unknown` for ASPA), so each can get its own action.  

Junos also supports native telemetry for RPKI sessions and extends route telemetry to support validation result and reasons for invalid routes.  

> *Note:* Junos native telemetry support for RPKI is limited to ROAs as of now in 26.4R1 and support for ASPA is forthcoming.

## Junos Building Blocks for Route Validation and OTC

Junos Release supports all three security features, along with additional support features to improve performance, resilience and flexibility of their deployment.  

- **Performance:** validation in BGP RIB shards, targeted re-evaluation on ROA changes, and ASPA re-evaluation optimization (in progress).
- **Resilience:** nonstop active routing with validation on the backup Routing Engine, multiple cache sessions with priority, and the local source file for a safe state at boot.
- **Flexibility:** named databases for custom records, cross-VRF validation, and telemetry.

Table: Junos building blocks for route validation and OTC

| Capability | Release | What it does | Why it matters |
|:-|:-|:-|:-|
| ASPA validation | Junos Release 26.4 | ASPA records over RPKI-RTR version 2; upstream and downstream path checks in import policy | Detects leaks and forged paths from anywhere |
| BGP Roles + OTC | Junos Release 25.2R1 | Role negotiation in the OPEN message with optional strict mode; automatic OTC marking and checking per RFC 9234; per-prefix role in policy for complex relationships | Prevents leaks by the local AS and detects leaks made earlier in the path; no RPKI needed |
| RPKI telemetry (ROA only) | Junos Release 23.4R1 | Native sensors for record counts and Invalid reasons | Visibility into what validation is doing |
| Local source file | Junos Release 22.4R1 | Load records from a local binary file into a named database, after syntax and semantic checks | Bootstrap and decouple from live cache behavior |
| Named validation databases | Junos Release 22.3R1 | Several independent record sets, each fed by its own sessions; selected by name in policy; usable across VRFs | Custom or stricter record sets for specific peerings |
| Origin validation | Junos Release 12.2 | ROA-based validation over RPKI-RTR, with Valid, Invalid and Unknown states in policy | Mature, widely deployed baseline |

**Statically configured records.** Junos Release supports statically configured ROA and ASPA records. An operator can use them to make custom additions to the respective validation databases.  

**Named databases for risky peerings.** Most sessions use the public RPKI view. Some peerings deserve more care: a new peer, an IXP route server, or a customer with a history of mistakes. With Junos named databases, an operator can keep a database with a custom record set, fed by a dedicated cache or file, and apply it only to those sessions.  

**The local source file.** With this Junos feature, the router can read ROA records from a local binary file and install them into a named validation database. This permits independence from the cache for origin validation. A slow, stalled or restarting cache server cannot ripple into the router.  

## Glossary

Table: Glossary of abbreviations

| Abbreviation | Meaning |
|:-|:-|
| APNIC | Asia Pacific Network Information Centre, the RIR for the Asia-Pacific region |
| AS | Autonomous System: a network under one routing policy, identified by an AS number |
| AS0 | In an ASPA, a provider entry meaning "this AS has no transit providers" |
| AS_SET | An unordered set of AS numbers in an AS path, created by route aggregation; deprecated by RFC 9774 |
| ASPA | Autonomous System Provider Authorization: a signed RPKI record listing an AS's transit providers |
| BGP | Border Gateway Protocol, the routing protocol between ASes on the Internet |
| CA | Certification Authority: signs RPKI objects; hosted by an RIR or run by the resource holder (delegated CA) |
| CDN | Content Delivery Network |
| DDoS | Distributed Denial of Service |
| eBGP | External BGP: a BGP session between two different ASes |
| FCC | US Federal Communications Commission |
| IANA | Internet Assigned Numbers Authority, the root of IP address and AS number allocation |
| IRR | Internet Routing Registry: unsigned databases of routing policy, often used to build filters |
| IXP | Internet Exchange Point |
| MANRS | Mutually Agreed Norms for Routing Security |
| MFA | Multi-factor authentication |
| NIST | US National Institute of Standards and Technology |
| OTC | Only to Customer: a BGP path attribute (RFC 9234) marking routes that may only be sent to customers |
| RFC | Request for Comments, the IETF's published standards documents |
| RIB | Routing Information Base: the router's table of BGP routes |
| RIPE NCC | Réseaux IP Européens Network Coordination Centre, the RIR for Europe, the Middle East and Central Asia |
| RIR | Regional Internet Registry: one of five registries that allocate IP addresses and AS numbers |
| ROA | Route Origin Authorization: a signed RPKI record saying which AS may originate a prefix |
| ROV | Route Origin Validation: checking a route's origin AS against ROAs |
| RPKI | Resource Public Key Infrastructure: certificates and signed objects for IP addresses and AS numbers |
| RPKI-RTR | RPKI-to-Router protocol: delivers validated records from a cache to routers (RFC 8210; version 2 adds ASPA) |
| RRDP | RPKI Repository Delta Protocol: HTTPS-based download of RPKI repositories |
| RS, RS-Client | Route Server and Route Server client: BGP roles at an IXP |
| RTBH | Remotely Triggered Black Hole: dropping traffic to a prefix on request |
| VRF | Virtual Routing and Forwarding: a separate routing instance on a router |
| VRP | Validated ROA Payload: a (prefix, max length, origin AS) entry produced by a validator |
| X.509 | The certificate format used by the RPKI, extended for IP addresses and AS numbers (RFC 3779) |

## References

- [RFC 3779](https://www.rfc-editor.org/rfc/rfc3779): X.509 Extensions for IP Addresses and AS Identifiers
- [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480): An Infrastructure to Support Secure Internet Routing (RPKI)
- [RFC 6811](https://www.rfc-editor.org/rfc/rfc6811): BGP Prefix Origin Validation
- [RFC 7908](https://www.rfc-editor.org/rfc/rfc7908): Problem Definition and Classification of BGP Route Leaks
- [RFC 8097](https://www.rfc-editor.org/rfc/rfc8097): BGP Prefix Origin Validation State Extended Community
- [RFC 8210](https://www.rfc-editor.org/rfc/rfc8210): The RPKI to Router Protocol, Version 1
- [RFC 9234](https://www.rfc-editor.org/rfc/rfc9234): Route Leak Prevention and Detection Using Roles in UPDATE and OPEN Messages
- [RFC 9319](https://www.rfc-editor.org/rfc/rfc9319): The Use of maxLength in the RPKI
- [RFC 9774](https://www.rfc-editor.org/rfc/rfc9774): Deprecation of AS_SET and AS_CONFED_SET in BGP
- [draft-ietf-sidrops-aspa-verification](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/): BGP AS_PATH Verification Based on ASPA Objects
- [draft-ietf-sidrops-aspa-profile](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/): A Profile for ASPA
- [draft-ietf-sidrops-8210bis](https://datatracker.ietf.org/doc/draft-ietf-sidrops-8210bis/): The RPKI to Router Protocol, Version 2
- [Secure BGP with ASPA: Preventing and fixing route leaks](https://community.networking.hpe.com/blogs/anton-elita/2026/07/13/secure-bgp-aspa-preventing-and-fixing-route-leak): HPE Networking TechPost by Anton Elita
- [BGP Route Leak Prevention (Junos documentation)](https://networkingdocs.hpe.com/documentation/us/en/software/junos/bgp/topics/topic-map/bgp-route-leak-prevention.html)
- [Feature Explorer: local source file for route validation](https://apps.juniper.net/feature-explorer/feature/6970)
- [RIPE NCC RPKI archive](https://ftp.ripe.net/rpki/)
- [NIST RPKI Monitor](https://rpki-monitor.antd.nist.gov/)
- [APNIC RPKI statistics](https://stats.labs.apnic.net/rpki)
- [rpki-client console](https://console.rpki-client.org/)
- [MANRS](https://manrs.org) and the [MANRS Observatory](https://observer.manrs.org/)

## Acknowledgements

Thanks to Anton Elita, Dmitry Shokarev and Jeff Haas for their contributions and comments.  

[^1]: Computed from [bgp.potaroo.net](https://bgp.potaroo.net/), Nov 2026.
