---
###
# Internet-Draft Markdown Template
#
# This template uses kramdown-rfc: https://github.com/cabo/kramdown-rfc
#
###
title: "Using ASPA-Derived Pseudo AS-SETs for BGP Customer Route Filtering"
abbrev: "ASPA-Derived AS-SETs"
category: bcp

docname: draft-jiang-grow-aspa-as-set-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: Operations and Management
workgroup: WG Working Group
keyword:
 - ASPA
 - BGP
 - RPKI
 - IRR
venue:
  group: WG
  type: Working Group
  mail: WG@example.com
  arch: https://example.com/WG
  github: USER/REPO
  latest: https://example.com/LATEST

author:
 -
    fullname: "Shenglin Jiang"
    organization: Zhongguancun Laboratory
    city: Beijing
    country: China
    email: "jiangshl@zgclab.edu.cn"
 -
    fullname: "Ke Xu"
    organization: Tsinghua University
    city: Beijing
    country: China
    email: "xuke@tsinghua.edu.cn"
 -
    fullname: "Qi Li"
    organization: Tsinghua University
    city: Beijing
    country: China
    email: "qli01@tsinghua.edu.cn"
 -
    fullname: "Xiaoliang Wang"
    organization: Tsinghua University
    city: Beijing
    country: China
    email: "wangxiaoliang0623@foxmail.com"

normative:
  RFC2119:
  RFC8174:
  RFC2622:
  RFC5396:
  I-D.ietf-sidrops-aspa-profile:
  I-D.ietf-sidrops-aspa-verification:

informative:
  RFC4012:
  RFC5398:
  RFC6811:
  RFC7454:
  RFC9774:
  I-D.ietf-grow-routing-ops-sec-inform:

...

--- abstract

Internet Routing Registry (IRR) AS-SETs are widely used by network operators to construct BGP customer route filters. Maintaining accurate and complete AS-SETs can be operationally challenging, particularly in networks with frequently changing customer relationships.

This document describes the use of ASPA-derived pseudo AS-SETs, which dynamically represent sets of Autonomous Systems derived from validated Autonomous System Provider Authorization (ASPA) data.

Network operators can explicitly reference these pseudo AS-SETs alongside conventional IRR AS-SETs to construct customer route filters. This approach allows operators to selectively incorporate ASPA information into existing IRR-based filtering practices while retaining control over the composition of individual AS-SETs.

--- middle

# Introduction

A transit provider can use an Internet Routing Registry (IRR) AS-SET supplied by a customer to construct a Border Gateway Protocol (BGP) import filter {{?RFC7454}} {{?I-D.ietf-grow-routing-ops-sec-inform}}. The set identifies the autonomous systems (ASes) expected to originate the routes advertised by the customer. The provider uses the resulting AS numbers (ASNs) to obtain the prefixes associated with each origin AS.

When a customer begins providing transit to a downstream AS, a delay in adding the downstream ASN to the AS-SET can cause the provider to reject legitimate routes. Conversely, an entry that remains after transit service ends can leave the filter more permissive than intended.

An Autonomous System Provider Authorization (ASPA) object in the Resource Public Key Infrastructure (RPKI) identifies the providers authorized by the holder of an ASN. Validated ASPA data can also be used to identify the ASes that list a given AS as a provider. This document defines a name for the resulting set of ASNs so that an operator can reference it in a Routing Policy Specification Language (RPSL) AS-SET or directly in a routing policy.

This document specifies the naming convention, membership criteria, and requirements for IRR implementations. It also describes operational practices for constructing customer route filters for IPv4 and IPv6 unicast. It defines no new RPKI signed object, RPSL object class, or BGP protocol extension.

# Terminology and Conventions

## Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 {{!RFC2119}} {{!RFC8174}} when, and only when, they appear in all capitals, as shown here.

## Terms

In this document, AS-SET denotes an RPSL as-set object as defined in Section 5.1 of {{!RFC2622}}. The members attribute can list ASNs and the names of other AS-SETs. The BGP AS_SET path segment {{?RFC9774}} is distinct from the RPSL object.

An ASPA-derived pseudo AS-SET (hereafter, pseudo AS-SET) is a named set of ASNs whose membership is derived from validated ASPA data as specified in Section 3.2.

The referenced AS is the AS identified by the ASN in the name of a pseudo AS-SET. A referring AS-SET is an AS-SET whose members attribute includes that name.

A filter consumer is an operator that uses an AS-SET to construct a BGP import filter for routes received from a customer.

# The ASPA-Derived Pseudo AS-SET

## Global Naming Convention

Operators and IRR implementations MUST use the following form for the name of a pseudo AS-SET.

~~~
AS<number>:AS-ASPA
~~~

Here, `<number>` denotes the ASN of the referenced AS in asplain notation {{!RFC5396}}. For example, the pseudo AS-SET for AS200 is named AS200:AS-ASPA.

The fixed suffix AS-ASPA identifies the pseudo AS-SET. The name has the same meaning in all IRRs.

The name conforms to the hierarchical naming syntax of {{!RFC2622}}. Maintainers MUST NOT use this form for new, manually populated AS-SETs.

## Membership

Let P denote the ASN of the referenced AS and D an ASN distinct from P. D is a member of the pseudo AS-SET for P if and only if authorized(D, P) returns Provider+. The provider authorization function is defined in {{!I-D.ietf-sidrops-aspa-verification}}. Its input for D is the union of the provider sets from valid ASPA objects for D, as specified in {{!I-D.ietf-sidrops-aspa-profile}}.

The relevant provider authorization is issued by D. P need not publish an ASPA for D to be a member. P is not a member of its own pseudo AS-SET.

Membership is not transitive. If E lists D as a provider and D lists P as a provider, E belongs to the pseudo AS-SET for P only if E also lists P.

D becomes a member when P first appears in the validated provider set for D. D ceases to be a member when that set no longer includes P.

## Requirements for IRR Implementations

IRR implementations SHOULD support the naming convention in Section 3.1 and the membership criteria in Section 3.2. They SHOULD support references to a pseudo AS-SET in the members attribute of an AS-SET and SHOULD support direct references wherever a routing policy permits an AS-SET name.

The operator of the referenced AS need not register the pseudo AS-SET or maintain a list of its members. Given the same validated ASPA data, IRR implementations derive the same membership for a given name.

# Recommended Operational Practices

## Explicit References

A maintainer MAY include the name of a pseudo AS-SET in the members attribute of an AS-SET. The reference contributes all current members of the pseudo AS-SET. Changes to that membership require no modification to the referring object.

A filter consumer SHOULD NOT add ASPA-derived members to a customer route filter unless the applicable AS-SET or routing policy explicitly references the pseudo AS-SET. The presence of an ASN in an AS-SET name or in a list of members does not constitute such a reference.

Before adding a reference, the maintainer SHOULD determine whether the intended routing policy permits the inclusion of all current and future members of the pseudo AS-SET.

## Combining Explicit and ASPA-Derived Membership

During partial deployment of ASPA, maintainers SHOULD retain conventional entries for intended origin ASes that are absent from the pseudo AS-SET. These can include ASes that have not published an ASPA and ASes that receive transit indirectly. To include routes originated by the referenced AS itself, the maintainer can list its ASN explicitly.

A maintainer MAY explicitly list an ASN that is also a member of the pseudo AS-SET. The explicit entry preserves the ASN's membership in the referring AS-SET if the provider authorization is withdrawn. Operators SHOULD NOT infer that an explicit entry is obsolete solely because the ASN is absent from the pseudo AS-SET.

Removing an explicit entry likewise has no effect on membership while the pseudo AS-SET still includes the ASN. When withdrawing an origin AS from a filter, operators SHOULD check both sources of membership.

## Direct Use in Routing Policy

An operator MAY use the name of a pseudo AS-SET directly in a routing policy. The membership criteria in Section 3.2 apply unchanged.

Before using a pseudo AS-SET as the sole source of origin ASNs, the operator SHOULD verify that it covers all intended origins. In particular, such a policy excludes routes originated by the referenced AS itself.

## Customer Route Filtering

For each origin ASN, the filter consumer determines the permitted prefixes and prefix lengths using its existing sources of routing policy information. These sources can include IRR route and route6 objects {{!RFC2622}} {{?RFC4012}}.

A filter consumer MUST NOT accept a route solely because its origin ASN is a member of a pseudo AS-SET. The consumer SHOULD apply the same prefix, prefix length, origin, AS path, and service-specific checks to routes from ASPA-derived members as to routes from explicitly listed members. This document does not modify route origin validation {{?RFC6811}} or ASPA-based validation of the BGP AS_PATH attribute {{!I-D.ietf-sidrops-aspa-verification}}.

## Deployment Considerations

Before deploying a reference, the maintainer and filter consumer SHOULD verify that the IRRs and filter generation tools in use support the naming convention and membership criteria in Section 3. Acceptance of the name as syntactically valid RPSL does not establish support for the pseudo AS-SET.

Operators SHOULD compare the origin ASNs and prefix filters generated with and without the reference. They SHOULD verify that the resulting changes are consistent with the intended import policy.

A change in validated ASPA data can alter a filter even when the referring AS-SET has not changed. Operators SHOULD monitor such changes and SHOULD record the source of each addition to or removal from the filter.

# Operational Example

AS64496 provides transit to AS64497, AS64498, and AS64500. Its upstream provider uses AS64496:AS-CUSTOMERS to construct an import filter for routes received from AS64496. The ASNs in this example are reserved for documentation {{?RFC5398}}.

AS64498 has two providers. AS64499 receives transit from AS64497, and AS64500 has not published an ASPA. The following table shows the initial ASPA data.

~~~
Customer AS       Providers in validated ASPA data
AS64497           AS64496
AS64498           AS64496, AS64501
AS64499           AS64497
AS64500           No attestation
~~~

The pseudo AS-SET AS64496:AS-ASPA contains AS64497 and AS64498. AS64499 lists only AS64497 as a provider and is therefore not a member.

AS64496 lists its own ASN and AS64500 explicitly and references AS64496:AS-ASPA. The following RPSL excerpt shows the relevant attributes.

~~~
as-set:     AS64496:AS-CUSTOMERS
members:    AS64496, AS64500
members:    AS64496:AS-ASPA
~~~

The upstream provider initially obtains four origin ASNs. The following table shows how the effective membership changes as downstream ASes publish ASPAs. The RPSL object remains unchanged throughout the example.

~~~
Initial state
  AS64496:AS-ASPA       AS64497, AS64498
  AS64496:AS-CUSTOMERS  AS64496, AS64497, AS64498, AS64500

AS64502 lists AS64496
  AS64496:AS-ASPA       AS64497, AS64498, AS64502
  AS64496:AS-CUSTOMERS  AS64496, AS64497, AS64498, AS64500, AS64502

AS64500 also lists AS64496
  AS64496:AS-ASPA       AS64497, AS64498, AS64500, AS64502
  AS64496:AS-CUSTOMERS  AS64496, AS64497, AS64498, AS64500, AS64502
~~~

Once the validated ASPA data reflects the authorization by AS64502, the upstream provider can identify AS64502 as a candidate origin without waiting for an update to AS64496:AS-CUSTOMERS.

When AS64500 subsequently lists AS64496 as a provider, the pseudo AS-SET gains a member. The set of candidate origins remains unchanged because AS64500 was already listed explicitly.

An upstream provider can also reference the pseudo AS-SET directly. The following RPSL excerpt illustrates the origin selection component of an import policy.

~~~
import: from AS64496 accept AS64496:AS-ASPA
~~~

With the initial ASPA data, this expression selects routes originated by AS64497 and AS64498. It does not select routes originated by AS64496 or AS64500.

# Security Considerations

A Provider+ result can indicate that the referenced AS is a non-transparent route server. In a complex relationship, the referenced AS may provide transit for only a subset of prefixes {{!I-D.ietf-sidrops-aspa-verification}}. An ASPA specifies neither the prefixes covered by the agreement nor the interconnection points at which they may be advertised. Membership in a pseudo AS-SET therefore does not establish that a particular route may be advertised on a given BGP session.

# IANA Considerations

This document requests no IANA actions.

--- back
