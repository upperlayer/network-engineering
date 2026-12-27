# BGP flashcards — weekly recall

Start with the first seven if you only have five minutes. Answer aloud before opening each card. Mark any hesitation and revisit it next time.

<details>
<summary>1. What is BGP and what transport does it use?</summary>

BGP is a path-vector routing protocol that exchanges reachability and selects paths using policy. It runs over TCP, port 179.

</details>

<details>
<summary>2. What is the difference between eBGP and iBGP?</summary>

eBGP peers belong to different ASes; iBGP peers belong to the same AS.

</details>

<details>
<summary>3. Name the six BGP states in order.</summary>

Idle → Connect → Active → OpenSent → OpenConfirm → Established.

</details>

<details>
<summary>4. A BGP peer is stuck in Active. What does that indicate?</summary>

TCP connection establishment is failing or being retried. Check reachability, correct peer/source IP, TCP 179 and authentication.

</details>

<details>
<summary>5. Name the four original BGP message types and their purpose.</summary>

OPEN: negotiate and identify the peer. UPDATE: advertise/withdraw routes. KEEPALIVE: maintain the session. NOTIFICATION: report an error and close the session.

</details>

<details>
<summary>6. Which message carries the proposed hold time? What are the Cisco IOS default timers?</summary>

OPEN carries the hold time. Default Keepalive: 60 seconds; Hold: 180 seconds. The lower advertised Hold time is negotiated.

</details>

<details>
<summary>7. Does BGP send its entire routing table every 60 seconds?</summary>

No. After the initial exchange, BGP generally sends incremental updates as routes change. Keepalive maintains the session.

</details>

<details>
<summary>8. What are all twelve Cisco best-path checks, in order?</summary>

1. Weight, 2. Local Preference, 3. Locally originated, 4. AS_PATH, 5. Origin, 6. MED, 7. eBGP over iBGP, 8. lowest IGP cost to BGP next hop, 9. oldest eBGP path, 10. lowest router ID, 11. shortest CLUSTER_LIST, 12. lowest neighbor IP. This is a simplified sequence without the optional multipath step.

</details>

<details>
<summary>9. Weight — scope, defaults, preferred value and direction?</summary>

Local to the router and never advertised. Learned routes: 0. Locally originated: 32,768. Higher wins; influences that router's outbound choice.

</details>

<details>
<summary>10. Local Preference — scope, default, preferred value and direction?</summary>

Shared with iBGP peers in the AS; Cisco IOS default 100. Higher wins; influences the AS's outbound exit.

</details>

<details>
<summary>11. Locally originated versus Origin?</summary>

Locally originated asks whether this router injected the route into BGP. Origin is an attribute carried with the route: IGP (i) is preferred, then EGP (e), then incomplete (?). A network statement normally sets i; redistribution normally sets ?.

</details>

<details>
<summary>12. Why does an AS-path prepend influence incoming traffic?</summary>

It advertises extra copies of your own AS, making the route longer and less attractive to remote peers, if earlier criteria tie.

</details>

<details>
<summary>13. Two links to the same ISP: want their traffic to enter on B. Which link should receive lower advertised MED?</summary>

B. Advertise lower MED on B and higher on A. MED is a hint to the neighboring AS; lower wins if earlier criteria tie, usually for paths from the same neighboring AS.

</details>

<details>
<summary>14. How do I make my own traffic leave through a specific ISP instead?</summary>

Apply a higher local preference to routes received from that ISP across your AS, or higher weight on a single Cisco router.

</details>

<details>
<summary>15. Both paths are eBGP and earlier attributes tie. What comes after eBGP/iBGP?</summary>

Lowest IGP cost to the BGP next hop. This is local route-resolution cost, not AS-path length or an iBGP cost attribute.

</details>

<details>
<summary>16. What are the final four tie-breakers in the simplified Cisco sequence?</summary>

Oldest eBGP path (not oldest neighbor session), lowest BGP router ID, shortest CLUSTER_LIST length, lowest neighbor IP address.

</details>

<details>
<summary>17. How do I verify a BGP change from control plane to data plane?</summary>

show ip bgp `<prefix>` → show ip route `<prefix>` → show ip cef `<prefix>` → sourced traceroute or ping. A selected BGP path is not automatically proof of forwarding.

</details>

[Fundamentals](README.md) · [Best-path selection](02-bgp-best-path-selection.md) · [Nine-router lab](../labs/01-bgp-path-selection.md)
