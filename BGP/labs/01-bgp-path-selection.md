# Lab 01 — BGP best-path selection and traffic engineering

**Environment:** Cisco Modeling Labs (IOS virtual routers)  
**Lab dates:** 25–27 December 2026  
**Scope:** Isolated simulated topology; addresses below are lab-only.

## Objective

Demonstrate how BGP chooses between multiple valid paths, apply a prefix-specific policy, and verify the change using routing and forwarding evidence.

## Topology

```mermaid
flowchart TD
  R1["R1 · AS65001"] --- R2["R2 · AS65002"]
  R1 --- R3["R3 · AS65003"]
  R2 --- R3
  R2 --- R4["R4 · AS65004"]
  R3 --- R5["R5 · AS65005"]
  R4 --- R6["R6 · AS65004"]
  R4 --- R8["R8 · AS65004"]
  R5 --- R7["R7 · AS65005"]
  R5 --- R8
  R6 --- R9["R9 · AS65009"]
  R7 --- R9
  R8 --- R9
```

iBGP sessions: R4–R6, R4–R8 and R5–R7. Other links shown are eBGP.

R9 learns the R1 loopback prefix (1.1.1.1/32) via R6, R7 and R8. The three next hops are respectively 10.0.69.1, 10.0.79.1 and 10.0.89.1.

## Experiment 1 — establish a baseline

Before manipulating path attributes, verify end-to-end reachability.

```text
R9#ping 1.1.1.1 source 9.9.9.9
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 4/5/7 ms
```

Observed BGP table on R9, summarized from the lab output:

| Next hop | AS path | Local preference | Origin | Best |
|---|---|---:|---|---|
| R6 — 10.0.69.1 | 65004 65002 65001 | 100 | IGP | No |
| R7 — 10.0.79.1 | 65005 65003 65001 | 100 | IGP | Yes |
| R8 — 10.0.89.1 | 65004 65002 65001 | 100 | IGP | No |

All three paths are valid, external and have equal AS-path lengths. The exact later tie-break responsible for the initial choice was not isolated.

## Experiment 2 — selectively prepend AS 65005

**Prediction:** If R7 adds two extra copies of its AS to its outbound advertisement, R9 will prefer one of the shorter alternative paths, provided earlier criteria are equal.

On R7, match the intended destination using a prefix list, then apply a route map to the advertisement sent toward R9.

```cisco
ip prefix-list PRE-PEND permit 1.1.1.1/32

route-map ADDING_MORE_AS_PATH permit 10
 match ip address prefix-list PRE-PEND
 set as-path prepend 65005 65005
route-map ADDING_MORE_AS_PATH permit 20

router bgp 65005
 neighbor 10.0.79.2 route-map ADDING_MORE_AS_PATH out
```

The second permit sequence passes other routes unchanged. The first iteration had no match clause, so every advertised prefix would have been modified. Adding an exact prefix match and a catch-all permit made the change selective.

```cisco
clear ip bgp 10.0.79.2 soft out
```

**Observed on R9 (1.1.1.1/32):**

| Next hop | AS path | Best |
|---|---|---|
| R6 | 65004 65002 65001 | No |
| R7 | 65005 65005 65005 65003 65001 | No |
| R8 | 65004 65002 65001 | Yes |

For the additional R1 prefix 111.111.111.111/32, R7 still advertised the original three-AS path: `65005 65003 65001`. R9 retained three paths, confirming the policy did not prepend that prefix.

**Result:** Selective AS-path prepending worked. R9 chose R8 for 1.1.1.1/32 without losing the other paths.

## Experiment 3 — weight overrides AS-path length

A new R1 prefix, 10.255.1.1/32, was added to R7's prepend list. On R9, an inbound route map from R7 was used to assign a weight of 500 to that prefix.

Relevant policy configuration (lab excerpt):

```cisco
ip prefix-list PRE-PEND permit 10.255.1.1/32

route-map ADDING_WEIGHT permit 10
 match ip address prefix-list PRE-PEND
 set weight 500
route-map ADDING_WEIGHT permit 20

router bgp 65009
 neighbor 10.0.79.1 route-map ADDING_WEIGHT in
```

```cisco
clear ip bgp 10.0.79.1 soft in
show ip bgp 10.255.1.1
```

**Observed:** R7 became best with weight 500 even though its advertised AS path was still longer. Weight is evaluated before AS-path length, only on the router where configured. Weight does not remove prepended AS numbers.

A route-map troubleshooting lesson: an access-list match is not a prefix-list match, and a weight action placed below an empty permit sequence is never reached. Correct the match syntax and put the action in the same matching sequence.

## Experiment 4 — BGP session authentication (27 December)

On the R7–R9 peering, enabling authentication on only one side and resetting the TCP session caused the BGP adjacency to enter Active. Basic IP reachability was still working, and the TCP investigation showed a connection attempt stuck in SYN-SENT. Removing the authentication settings restored the session. Reapplying a matching lab secret to both peers and resetting allowed it to establish again.

Configuration pattern (secret deliberately omitted):

```cisco
! R9
router bgp 65009
 neighbor 10.0.79.1 password <shared-secret>

! R7
router bgp 65005
 neighbor 10.0.79.2 password <shared-secret>
```

The exact cause of the initial failure was not definitively isolated. The recovery demonstrated that the basic peering was functional and that matching authentication could be established.

## Verification and operational takeaways

- `show ip bgp <prefix>` — check candidate paths and selected best path.
- `show ip route <prefix>` — check the installed routing-table entry.
- `show ip cef <prefix>` — check forwarding resolution.
- `traceroute <prefix> source 9.9.9.9` — verify the actual path in a lab.
- `show ip bgp summary` and `show tcp brief all` — verify session state and TCP connectivity.
- Use inbound weight/local preference for local outbound route choice; advertise AS-path prepends or MED to influence remote inbound traffic.
- Scope changes to the intended neighbor and prefix; use a soft refresh for policy changes. Authentication tests require a TCP session restart, which is disruptive and should target only the intended lab peer.

## Next steps

- Practice MED with two routes from the same neighboring AS, equal earlier attributes, and different MEDs.
- Exercise route-reflector loop prevention and session hardening.
- Repeat a rollback test and capture the resulting route and forwarding tables.

---

Upper Layer · Build. Break. Troubleshoot. Automate.
