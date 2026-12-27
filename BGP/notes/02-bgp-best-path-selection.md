# Cisco BGP best-path selection — quick recall

BGP evaluates valid candidate paths **in order**. If a step produces a winner, it does not continue to the next step.

This is the simplified Cisco IOS twelve-check sequence for revision, excluding the optional multipath installation step. These are selection criteria; not all are BGP attributes carried in UPDATE messages.

| # | Check | Rule | Interview explanation |
| ---: | --- | --- | --- |
| 1 | Weight | Highest | Local to one router; never advertised. Learned routes default to 0; locally originated routes default to 32,768. Steers outbound traffic from that router. |
| 2 | Local Preference | Highest | Defaults to 100 on Cisco IOS. Shared with iBGP peers within the AS. Steers outbound traffic toward the preferred exit. |
| 3 | Locally Originated | Prefer local | Prefer a route that this router itself introduced into BGP, rather than one received from a BGP peer. |
| 4 | AS_PATH | Shortest | Prefer the route with fewer AS entries. Advertising prepends can influence incoming traffic by making a path less attractive. |
| 5 | Origin | IGP (i) → EGP (e) → incomplete (?) | Indicates how a route originated in BGP. A network statement normally sets IGP; redistribution normally sets incomplete. |
| 6 | MED | Lowest | A hint to the neighboring AS about which entry link to use. Normally compared only between paths from the same neighboring AS. |
| 7 | eBGP vs iBGP | Prefer eBGP | If earlier checks tie, prefer a path learned from an external BGP peer over an internal peer. |
| 8 | IGP cost to next hop | Lowest | Prefer the path whose BGP next hop has the lowest internal routing cost to reach. |
| 9 | Oldest eBGP path | Oldest | Prefer the external path received earliest, if both are eBGP. Helps avoid unnecessary path changes. |
| 10 | BGP router ID | Lowest | Prefer the path advertised by the peer with the lower BGP router ID (or originator ID for reflected routes). |
| 11 | CLUSTER_LIST length | Shortest | Prefer the route that passed through fewer route-reflector clusters when applicable and earlier criteria tie. Not the lowest numerical cluster ID. |
| 12 | Neighbor IP address | Lowest | If still tied, prefer the path learned from the lower peer IP address. |

## Direction of traffic engineering

| Goal | Typical policy |
| --- | --- |
| My router sends traffic out through a specific neighbor | Weight on received routes |
| My entire AS chooses a specific exit | Local preference on received routes |
| Neighboring network sends traffic into a specific link | Advertise a lower MED on that link, usually for the same neighboring AS; or prepend on the less-preferred path |
| Stop receiving a particular route | Inbound prefix list / route map (filtering, not a preference attribute) |

**Remember MED:** I advertise MED to influence how a neighbor sends packets toward me. A MED I receive can influence which path I use to send packets toward that neighbor. Earlier attributes and the neighbor's policy can override my hint.

## Weekly recall

1. Say all twelve checks, in order, without looking.
2. Explain Weight versus Local Preference and their scope.
3. Two equal paths from the same ISP: how do I influence traffic entering my network over link B?
4. Explain the difference between locally originated and Origin.
5. Explain why the lowest router ID is not necessarily the same thing as the lowest neighbor IP.

Verify with `show ip bgp <prefix>`, then `show ip route <prefix>` and `show ip cef <prefix>` as appropriate.

[Official Cisco best-path algorithm](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html) · [BGP fundamentals](README.md) · [Nine-router path-selection lab](../labs/01-bgp-path-selection.md)
