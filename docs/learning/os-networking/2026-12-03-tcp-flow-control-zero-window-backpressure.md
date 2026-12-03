# TCP Flow Control, Zero Windows, and Application Backpressure

**Date:** 2026-12-03  
**Domain:** Operating Systems & Computer Networks  
**Level:** Intermediate–Advanced  
**Prerequisites:** TCP sequence numbers and acknowledgements, sockets, basic Linux process and memory concepts

## 1. The problem: a fast sender can overwhelm a slow receiver

TCP provides a reliable ordered byte stream, but reliability alone does not protect a receiver whose application is temporarily unable to consume incoming bytes. A server may be CPU-bound, blocked on disk, paused by a garbage-collection cycle, or simply not calling `recv()` quickly enough. Bytes accumulate in the kernel receive queue. If the queue approaches its limit, the receiver must tell its peer to stop sending new data.

That is **receiver flow control**. It is distinct from congestion control: flow control protects the endpoint; congestion control protects the network path.

This lesson follows the data path from an application that stops reading, through the kernel receive buffer and advertised TCP window, to zero-window probes and recovery. It also explains how application-level backpressure should be designed so TCP is a safety mechanism rather than the only queue-management strategy.

## 2. The two independent limits on sending

At a sender, the amount of new data that may be in flight is constrained by two windows:

- **Receive window (`rwnd`)**: advertised by the peer; bounds data the receiver is prepared to buffer.
- **Congestion window (`cwnd`)**: maintained by the sender's congestion-control algorithm; bounds data the network is believed able to carry.

A useful approximation is:

```text
usable in-flight allowance = min(rwnd, cwnd) - bytes_in_flight
```

The sender cannot send beyond either limit. A large `cwnd` does not override a small `rwnd`; a large `rwnd` does not override congestion control.

The advertised receive window describes the receiver's currently available sequence-space capacity, not an application-level promise that data has already been processed. TCP acknowledges bytes as they are accepted by the receiving TCP implementation, not after business logic commits them.

### Receive-window scaling

The TCP header's 16-bit window field has a maximum unscaled value of 65,535 bytes. The Window Scale option, negotiated during the handshake, allows larger windows by applying a shift to the advertised value. This matters on high-bandwidth, high-round-trip-time paths, where the bandwidth-delay product can be much larger than 64 KiB.

For example, a 1 Gbit/s path with a 40 ms RTT has a bandwidth-delay product of roughly 5 MB. A receive window much smaller than this can cap throughput even if the network and sender are otherwise capable.

## 3. What happens when the application stops reading?

Consider a TCP server:

1. The peer sends stream bytes.
2. The local TCP stack validates sequence numbers and places payload in the socket receive queue.
3. The application eventually calls `recv()`, copying or otherwise consuming available bytes.
4. If the application stops reading, queued bytes accumulate.
5. As available receive-buffer capacity falls, the kernel advertises a smaller receive window.
6. If no usable capacity remains, it advertises a **zero window**.

The sender then stops transmitting new data. Already in-flight bytes and acknowledgements still need normal protocol handling; zero window does not mean the connection has vanished.

A zero window is therefore a form of transport-level backpressure. It is not inherently an error. A receiver can legitimately pause a sender while it drains its queue.

### Zero-window probing

There is a subtle liveness problem: suppose the receiver advertises zero, then later the application reads data and space becomes available. What if the window-update ACK is lost? The sender might otherwise wait forever, believing the window remains closed.

TCP solves this with **zero-window probes**. The sender periodically sends a probe (typically involving one byte of data or a retransmission) so the receiver responds with its current acknowledgement and window. RFC 9293 specifies probing and recommends increasing the interval between successive probes exponentially.

A receiver may keep its advertised window closed for an extended period. As long as it continues acknowledging probes, the sender can keep the connection alive, subject to implementation resource policies and application timeouts.

## 4. Worked example: a slow consumer

Assume a receiver has 256 KiB of effective receive-buffer capacity available for this connection. Its application initially reads at 20 MiB/s while the sender produces at 30 MiB/s.

The queue grows at approximately:

```text
30 - 20 = 10 MiB/s
```

Ignoring protocol overhead and changing buffer limits, 256 KiB fills in about:

```text
0.25 MiB / 10 MiB/s = 0.025 seconds
```

The kernel's advertised window contracts as the queue fills and may reach zero. The sender pauses new data. Later, the application drains 128 KiB. The receiver can advertise newly available capacity; the sender resumes within both its receive-window and congestion-window limits.

This example illustrates an important distinction: TCP can prevent unbounded delivery into this socket, but it does not remove the backlog from the sender's application, a proxy queue, or an upstream message broker. Backpressure must propagate through the whole system if memory is to remain bounded end to end.

## 5. Engineering scenario: streaming gateway under downstream slowdown

Imagine an API gateway streaming a large response from an upstream service to a mobile client. The mobile connection becomes slow. The gateway's downstream socket send buffer fills, so its writes block or return partial progress. If the gateway continues eagerly reading upstream data into an unbounded userspace queue, TCP's downstream flow control merely moves the memory problem into the gateway process.

A robust design:

1. Use bounded per-connection buffers.
2. When the downstream queue crosses a high-water mark, pause upstream reads.
3. Resume upstream reads only after the queue falls below a low-water mark (hysteresis avoids rapid pause/resume oscillation).
4. Propagate cancellation when the client disconnects.
5. Set explicit request/stream deadlines and maximum buffered bytes.
6. Measure queue depth, time spent backpressured, socket memory, and write-block duration.

The kernel receive window protects each TCP receiver. Application-level pause/resume ensures the gateway does not replace a bounded kernel queue with an unbounded heap queue.

## 6. Linux observability and practical diagnosis

Start with socket state and queue information:

```bash
ss -tinm
```

Useful fields vary by kernel/iproute2 version, but inspect receive/send queue sizes, socket memory, retransmission information, RTT, and congestion state. For aggregate TCP counters:

```bash
nstat -az | grep -E 'TCPToZeroWindowAdv|TCPFromZeroWindowAdv|TCPWantZeroWindowAdv'
```

Linux documents counters for transitions to and from zero receive window. These counters are system-wide, so correlate them with per-socket observations and workload timing.

A packet capture can reveal advertised windows and zero-window probes:

```bash
sudo tcpdump -i any -nn -s 0 -w trace.pcap 'tcp port 443'
```

Open the capture in Wireshark and inspect the TCP window field, Window Scale negotiation, ACKs, and zero-window probe annotations. Capture only where authorized and account for TLS: payload may be encrypted, but TCP headers and timing remain observable.

A useful diagnosis sequence:

- Is the receiver advertising a small or zero window?
- Is the receiving application reading slowly or blocked?
- Is the socket receive queue growing?
- Is the sender blocked by `rwnd` or by `cwnd`/loss?
- Is a proxy or application queue growing despite transport backpressure?
- Does the window reopen after the consumer resumes?
- Are probes acknowledged, or is the connection actually failing?

Do not assume every low-throughput connection is congestion. A zero advertised receive window points to receiver capacity; loss, retransmissions, and a small congestion window point toward a different bottleneck.

## 7. Silly Window Syndrome and small updates

If a receiver advertises tiny increments of free space, the sender may transmit very small segments. Header and per-packet processing overhead can dominate useful payload. This is known as **Silly Window Syndrome (SWS)**.

TCP uses sender- and receiver-side avoidance algorithms to avoid inefficient tiny-window behavior. Nagle's algorithm is related but not identical: it limits sending small segments when unacknowledged data exists, whereas SWS avoidance controls small increments in the usable window. They solve complementary problems and can interact with latency-sensitive applications.

Do not disable Nagle or alter socket settings reflexively. First establish whether small writes, delayed ACKs, tiny window updates, or application buffering are actually responsible for the observed latency.

## 8. Trade-offs and design choices

| Choice | Benefit | Cost / risk |
|---|---|---|
| Larger receive buffers | Better throughput on high-BDP paths; absorbs bursts | More kernel memory per connection; can hide slow consumers longer |
| Smaller bounded application queues | Predictable memory and earlier backpressure | More frequent producer pauses; may reduce burst absorption |
| High/low watermarks | Avoids pause/resume thrashing | Requires tuning and correct state transitions |
| Read deadlines / idle timeouts | Bounds resource occupancy | Can terminate legitimately slow clients |
| Drop or shed slow consumers | Protects service capacity | Data loss or client-visible failures |
| Unbounded buffering | Smooths temporary bursts | Memory exhaustion and latency amplification |

Buffer sizing should account for connection count, RTT, bandwidth-delay product, and process/kernel memory budgets. Raising `SO_RCVBUF` globally is not a universal performance fix. Linux autotuning and per-socket behavior matter; verify actual values and kernel documentation for the deployed version.

## 9. Common pitfalls

- **Confusing flow control with congestion control.** `rwnd` protects receiver capacity; `cwnd` protects the network.
- **Treating zero window as a broken connection.** It can be a normal, temporary pause.
- **Assuming TCP ACK means application processing.** It means the TCP stack acknowledged sequence-space data, not that a database write or business operation completed.
- **Ignoring userspace queues.** TCP backpressure cannot bound queues that the application continues to fill.
- **Increasing buffers without a memory budget.** Per-socket buffers multiply across thousands of connections.
- **Using only aggregate counters.** System-wide counters need per-socket and application correlation.
- **Setting arbitrary timeouts.** Slow consumers, network stalls, and dead peers are different cases; use explicit service-level policy.

## 10. Interview questions

1. Explain the difference between `rwnd` and `cwnd`. Which one limits a sender when the receiver application stops reading?
2. Why are zero-window probes necessary? What liveness issue do they address?
3. Can a TCP sender continue sending data after receiving a zero window? Discuss in-flight data and probes.
4. Why can increasing `SO_RCVBUF` improve throughput but worsen memory pressure?
5. A service has low throughput, no meaningful packet loss, and repeated zero-window advertisements. Where would you investigate first?
6. How would you propagate backpressure across a gateway, an upstream HTTP client, and a bounded worker queue?
7. Compare Nagle's algorithm with Silly Window Syndrome avoidance.

## 11. Practical exercise

Build a small TCP receiver and sender in C++ or Python.

- Receiver accepts one connection but intentionally sleeps between reads.
- Sender continuously writes numbered, fixed-size records.
- Run once with a fast reader and once with a deliberately slow reader.
- Observe `ss -tinm` and a packet capture. Identify receive-window contraction, zero-window advertisements, probes, and reopening.
- Add a bounded userspace queue and high/low watermarks to a proxy-like relay. Pause upstream reads at the high watermark and resume below the low watermark.
- Record peak userspace memory, socket memory, throughput, and tail latency.

**Success criterion:** demonstrate that slowing the consumer causes bounded upstream production rather than unbounded queue growth, and explain which behavior came from TCP versus your application.

## 12. References

1. [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html) — current TCP specification; see zero-window probing and SWS avoidance in §3.8.6.
2. [Linux `tcp(7)` manual](https://man7.org/linux/man-pages/man7/tcp.7.html) — Linux TCP socket options and system behavior.
3. [Linux kernel documentation: SNMP counters](https://www.kernel.org/doc/html/latest/networking/snmp_counter.html) — meanings of zero-window and related TCP counters.
4. [Cloudflare: Optimizing TCP for high WAN throughput while preserving low latency](https://blog.cloudflare.com/optimizing-tcp-for-high-throughput-and-low-latency/) — practical discussion of receive buffers, window sizing, and Linux behavior.
5. [RFC 7323 — TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323.html) — window scaling and timestamps for high-bandwidth paths.

---

**Key takeaway:** TCP receive-window flow control protects a receiver's kernel buffers, but resilient services also need bounded application queues and explicit backpressure propagation. Diagnose `rwnd` and `cwnd` separately, then follow the queue through every layer.
