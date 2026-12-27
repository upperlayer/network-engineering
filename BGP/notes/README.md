# BGP — quick revision notes

[Next: Cisco BGP best-path selection — twelve checks](02-bgp-best-path-selection.md) · [Weekly flashcards](03-bgp-flashcards.md)

## BGP fundamentals

| Question | Recall |
| --- | --- |
| What is BGP? | Border Gateway Protocol; a path-vector routing protocol. |
| What does it do? | Exchanges reachability information between routers and selects the best path based on routing policy. |
| Transport protocol? | TCP, destination port **179**. |
| eBGP? | Peering between different autonomous systems (ASes). |
| iBGP? | Peering within the same AS. |
| How does it prevent AS loops? | Normally rejects an external route containing its own AS in AS_PATH. |

**How it works:** Establish TCP → exchange OPEN messages → confirm with KEEPALIVE → exchange UPDATE messages. BGP advertises changes rather than periodically resending its entire table.

## BGP neighbor states (in order)

| State | Meaning |
| --- | --- |
| 1. Idle | Initial or reset state. |
| 2. Connect | Trying to establish TCP connection. |
| 3. Active | TCP failed; trying again. |
| 4. OpenSent | OPEN sent; waiting for peer OPEN. |
| 5. OpenConfirm | OPEN accepted; waiting for KEEPALIVE. |
| 6. Established | Session up; routes can be exchanged. |

## BGP message types

| Message | Purpose |
| --- | --- |
| OPEN | Starts the BGP session; carries AS, router ID, hold time and capabilities. |
| UPDATE | Advertises or withdraws routes; carries path attributes. |
| KEEPALIVE | Keeps the session alive. |
| NOTIFICATION | Reports a protocol error and closes the session. |
| ROUTE-REFRESH | Requests routes again without restarting TCP; requires capability support. |

The first four are the original core message types.

## Timers (Cisco IOS defaults)

- **Keepalive:** 60 seconds.
- **Hold time:** 180 seconds; if no valid KEEPALIVE or UPDATE arrives within the negotiated hold time, the session expires.
- Peers negotiate the smaller advertised hold time. Keepalive is usually one-third of the hold time.

## Weekly active recall

Before reading the answers above, explain:

1. What is BGP, and which transport protocol and port does it use?
2. What are its six states, in order?
3. What are its four core messages, and what does each do?
4. What is the difference between Keepalive and Hold time?

Verification: `show ip bgp summary` and `show ip bgp neighbors <peer-IP>`.

[Back to BGP roadmap](../README.md) · [Nine-router lab](../labs/01-bgp-path-selection.md)
