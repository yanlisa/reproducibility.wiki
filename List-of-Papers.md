# List of suggested papers

Broadly speaking, our starting list contains congestion control algorithms, transport protocols, routing algorithms, network-limited application performance, and new topologies. This set of experiments provides a starting point, but we encourage you to propose experiments not on this list (with the same papers), as well as completely different papers.  We expect you to at least skim the entire list and skim a few papers before choosing.

Projects marked “?” or papers without any project ideas are open to any set of graphs or tables.

We also encourage you to look at recent papers from SIGCOMM and NSDI.

Instructors: Please feel free to add to this list, as it needs constant updating.

* [Transport Protocols / Congestion Control](#congestion-and-transport)
* [TCP](#tcp)
* [Routing](#routing)
* [Application Performance](#application)
* [Middleboxes](#middleboxes)
* [Network Management](#management)
* [Topologies / Architectures](#topology)
* [Wireless](#wireless)

<a name="congestion-and-transport"></a>
## Transport Protocols / Congestion Control
### CoDeL
* Website/paper: [Controlling Queue Delay](http://queue.acm.org/detail.cfm?id=2209336)
* Projects / tests: <http://www.bufferbloat.net/projects/codel/wiki/RRUL_test_suite>

### DCTCP
* Paper: <http://www.stanford.edu/~alizade/Site/DCTCP_files/dctcp-final.pdf> (SIGCOMM 2010)
* Idea: DCTCP is a TCP-like protocol for data center networks. DCTCP leverages Explicit Congestion Notification (ECN) in the network to provide multi-bit feedback to the end hosts. With commodity, shallow buffered switches, DCTCP delivers the same or better throughput than TCP, while using 90% less buffer space.
* Projects:
    * Replicate Figure 8: Incast in a data center yields high service delay variation due to timeouts.  Does jittering yield the 
    * Same reduction in 99th percentile and a similar increase in median?
    * Replicate Figure 12: Queue size variation as a function of # flows.
    * Eqn 13, Section 3.4: K > (C  * RTT) / 7.  Validate experimentally.  How sensitive is this parameter?
    * Replicate Fig 15: TCP-RED vs DCTCP
    * Replicate Fig 16: Convergence test

### HULL (High-bandwidth Ultra-Low Latency)
* Paper: [Less Is More: Trading a Little Bandwidth for Ultra-Low Latency in the Data Center](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/alizadeh) (NSDI 2012)
* Main Idea: drop the latency in a data center network to near zero by using Phantom Queues to deliver congestion signals before real congestion occurs.
* Projects:
    * Replicate Fig 12/13: comparing Hull to other methods.

### Oktopus
* Paper: [Towards Predictable Datacenter Networks] (http://conferences.sigcomm.org/sigcomm/2011/papers/sigcomm/p242.pdf) (SIGCOMM 2011)
* Idea: A virtual network abstraction provide data center network tenants with more predictable performance.
* Project: ?

### pFabric
* Papers: [pFabric: Minimal congestion control for datacenters](http://www.stanford.edu/~skatti/pubs/hotnets12-pfabric.pdf) (Hotnets 2012)
* Idea: replace FIFO queues by priority queues, encode priorities within packets to achieve better performance for short flows.

### RCP: Rate Control Protocol
* Website: <http://yuba.stanford.edu/rcp/>
* Flow Completion Time paper:  <http://yuba.stanford.edu/rcp/flowCompTime-dukkipati.pdf>
* Projects: show FCT for different WAN topologies (high RTT) and flows with multiple bottleneck links.

### Sprout/Mosh
* Papers:
   * Mosh: the mobile shell: <http://mosh.mit.edu/mosh-paper.pdf> (Usenix ATC), <http://mosh.mit.edu/>
   * Sprout: <http://nms.csail.mit.edu/papers/index.php?detail=220> (NSDI 2013)

### TIMELY
* Paper: [TIMELY: RTT-based Congestion Control for the Datacenter](http://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p537.pdf) (SIGCOMM 2015)
* Projects:
   * Figure emulation
   * Compare the performances of TIMELY and when the switch gives you exact occupancy information

### Verus: Congestion control for cellular networks
* Paper: [Adaptive Congestion Control for Unpredictable Cellular Networks](https://www.google.com/url?q=http://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p509.pdf&sa=D&ust=1503461897288000&usg=AFQjCNEG0ouXpKG6oELfjd04s0YdwDRgyg) (SIGCOMM 2015)

### XCP (eXplicit Congestion control Protocol)
* Paper: <http://conferences.sigcomm.org/sigcomm/2002/papers/xcp.pdf/> (SIGCOMM 2002)
* Website (w/ code and mailing list): <http://www.isi.edu/isi-xcp/>
* Idea: as the per-flow product of bandwidth and latency increases, TCP becomes inefficient and prone to instability. XCP generalizes the Explicit Congestion Notification proposal (ECN). XCP has a number of nice properties such as fair bandwidth allocation, high utilization, small standing queue size, and near-zero packet drops, with both steady and highly varying traffic.
* Project: ?

<a name="tcp"></a>
## TCP
### ASAP: A Low Latency Transport Layer
* Paper: [ASAP: A Low-Latency Transport Layer](http://conferences.sigcomm.org/co-next/2011/papers/1569469081.pdf) (CoNEXT 2011)
* Idea: for interactive network applications like browsers, RTTs for short connections cause slowdowns; ASAP removes between 1 and 2 of the RTTs.
* Projects: replicate Figure 3, overall download time for different algorithms

### TCP Fast Open
* Paper: [TCP Fast Open](https://research.google.com/pubs/pub37517.html) (CoNEXT 2011)
* Main Idea: by enabling data exchange during the initial handshake of TCP, an RTT can be avoided, reducing flow completion time.
* Projects: replicate Table 1 which looks at improvements in flow completion time for varying RTTs with and without TCP FO.

### MPTCP: Multi-path TCP
* Papers:
    * [Improving Datacenter Performance and Robustness with Multipath TCP](http://conferences.sigcomm.org/sigcomm/2011/papers/sigcomm/p266.pdf) (SIGCOMM 2011)
    * [How Hard Can It Be? Designing and Implementing a Deployable Multipath TCP](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/raiciu) (NSDI 2012)
    * [Design, implementation and evaluation of congestion control for multipath TCP](http://static.usenix.org/event/nsdi11/tech/full_papers/Wischik.pdf) (NSDI 2011)
    * [Linux MPTCP Web site](http://multipath-tcp.org/)
* Idea: by intelligently splitting the packets of a single TCP flow among multiple smaller subflows, data center applications can see more bandwidth and mobile clients can combine different interfaces types and reduce handover disruption.
* Projects:
    * Replicate receiver buffer size sensitivity results (throughput as a function of buffering, as in Figure 4, 5, 6 NSDI)
    * Expand buffer sizing results to handle a more realistic wireless case with jitter and/or drops (Fig 7 NSDI)
    * Replicate out-of-out buffering optimizations (Fig 8 NSDI)
    * Wireless handoffs using MPTCP.

### Increasing the TCP Initial Congestion Window
* Paper: [An Argument for Increasing TCP’s Initial Congestion Windows](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36640.pdf) (ACM CCR)
* Idea: many TCP connections go to small web page content that could fit in the initial TCP congestion window; increasing this window can reduce page load times.
* Projects: replicate graphs like those in Figure 5, 6, and 7 using emulated end hosts.

### Proportional rate reduction for TCP
* Paper: [Proportional Rate Reduction for TCP](http://dl.acm.org/citation.cfm?id=2068832&bnc=1) (IMC 2011)
* Idea: with higher loss rates, TCP doesn’t do so well and it slows down web downloads; the paper presents a way to fix this.
* Projects: ?

### Fun stuff with TCP
* TCP Congestion Control with a Misbehaving Receiver
   * Paper (CCR 1999): <http://cseweb.ucsd.edu/~savage/papers/CCR99.pdf>
   * Idea: There are simple attacks that allow a misbehaving receiver to drive a standard TCP sender arbitrarily fast, 
without losing end-to-end reliability. It is possible to modify TCP to eliminate this undesir- able behavior entirely.
   * Projects: replicate Figures 4, 5, 6: demonstrate the 3 TCP attacks
* Low-Rate TCP-Targeted Denial of Service Attacks
   * Paper (SIGCOMM 2003): <http://oriolrius.cat/article_fitxers/326/pdf/p75-kuzmanovic.pdf>
* Misbehaving TCP Receivers Can Cause Internet-Wide Congestion Collapse
   * Paper (CCS 2005): <http://www.cs.umd.edu/~capveg/optack/optack-ccs05.pdf>
   * Idea: opt-ack as a means to perform DoS attack.
   * Project: ?

### TCP pacing
* Paper: [Understanding the Performance of TCP Pacing](https://homes.cs.washington.edu/~tom/pubs/pacing.pdf) (INFOCOM 2000)
* Idea: evenly spacing packets sent into the network can improve fairness throughput, and drop rates, but increases synchronized losses and delays congestion signals.
* Project: ?

### TCP Pacing + Appenzeller’s Buffer Sizing Result
* Papers:
   * [Sizing Router Buffers](http://yuba.stanford.edu/~nickm/papers/sigcomm2004.pdf) (SIGCOMM 2004)
   * [Understanding the Performance of TCP Pacing](https://homes.cs.washington.edu/~tom/pubs/pacing.pdf) (INFOCOM 2000)
* Idea: TCP pacing (see above) potentially reduces the need for buffering.  So does the buffer sizing result from PA2.  What happens when you combine these together?  Can we get away with even fewer buffers?

<a name="routing"></a>
## Routing
### COPE: Traffic engineering
* Paper (Sigcomm 2006):  
   * <http://conferences.sigcomm.org/sigcomm/2006/discussion/showpaper.php?paper_id=9>
   * <http://www.cs.utexas.edu/~yzhang/talks/cope-sigc06.pdf>

### Load Balancing

### Hedera
* Paper: [Hedera: Dynamic Flow Scheduling for Data Center Networks](https://www.usenix.org/legacy/event/nsdi10/tech/full_papers/al-fares.pdf) (NSDI 2010)
* Idea: a centralized scheduler can reduce or even remove the effect of elephant-flow collisions in a datacenter with a Fat Tree topology.
* Projects:
    * Replicate aggregate bandwidth results for ECMP
    * Replicate Hedera global first-fit and simulated annealing results
    * Show how the scheduler frequency affects the performance

<a name="application"></a>
## Application Performance
### BitTorrent
* Paper: [Do incentives build robustness in BitTorrent?](http://www.michaelpiatek.com//papers/BitTyrant.pdf) (NSDI 2007)

### Streaming video performance (Netflix)
* Paper: [Confused, Timid and Unstable: Picking the right video rate is hard](http://yuba.stanford.edu/~huangty/imc012-huang.pdf) (IMC 2012)

### Streaming video performance (Control theoretic)
* Paper: [A Control-Theoretic Approach for Dynamic Adaptive Video Streaming over HTTP](http://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p325.pdf) (SIGCOMM 2015)

<a name="middleboxes"></a>
## Middleboxes
### Rollback recovery
* Paper: [Rollback-Recovery for Middleboxes](http://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p227.pdf) (SIGCOMM 2015)

<a name="management"></a>
## Network Management
### Consistent Network Updates
* Paper: [Abstractions for Network Update](http://www.cs.cornell.edu/~jnfoster/papers/frenetic-consistent-updates.pdf) (SIGCOMM 2012)
* Project:
    * Demonstrate how consistent updates transition the network safely between an initial and final configuration.
    * Evaluate overhead and compare with their results.

<a name="topology"></a>
## Topologies / Architectures
### Jellyfish
* Paper: [Jellyfish: Networking Data Centers Randomly (NSDI 2012)](http://pbg.cs.illinois.edu/papers/index.html#singla12jellyfish)
* Idea: random graph topology leads to easier incremental expansion and great flexibility in building networks.
* Project: replicate Figure 9

### BCube
* Paper: [BCube: A High Performance, Server-centric Network Architecture for Modular Data Centers](http://www.sigcomm.org/ccr/papers/2009/October/1594977.1592577) (Sigcomm 2009)
* Idea: A new network architecture specifically designed for shipping-container based, modular data centers. Servers act as not only end hosts, but also relay nodes for each other.
* Project: ?

### DCell
* Paper: [DCell: A Scalable and Fault-Tolerant Network Structure for Data Centers](http://research.microsoft.com/pubs/75988/dcell.pdf) (Sigcomm 2008):
* Idea: a novel network structure that has many desirable features for data center networking -- recursively defined structure, scalability with node degree, fault tolerance, and network capacity.
* Project:
   * Replicate Fig 11: TCP throughput with node and link failures.
   * Replicate Fig 12: Aggregate TCP Throughput under DCell and Tree.

### VL2 / PortLand:
* Papers:
   * VL2: [VL2: A Scalable and Flexible Data Center Network](https://www.microsoft.com/en-us/research/publication/vl2-a-scalable-and-flexible-data-center-network/?from=http%3A%2F%2Fresearch.microsoft.com%2Fpubs%2F80693%2Fvl2-sigcomm09-final.pdf)
   * Portland: [PortLand: A Scalable Fault-Tolerant Layer 2 Data Center Network Fabric](http://www.sigcomm.org/sites/default/files/ccr/papers/2009/October/1594977-1592575.pdf)

### Poincare
* Paper: [Poincare: a Hyperbolic Data Center Architecture](http://ieeexplore.ieee.org/document/6258127/) (ICDCS 2012)

<a name="wireless"></a>
## Wireless
### Wireless support in Mininet
* Idea: Mininet does not have any support to model wireless network characteristics.  There is a library of channel characteristics packaged as a Python module built for simulations.  The goal of this project is to expose similar API for Mininet so you can run real applications.
* Wireless modules: <http://www.yonch.com/wireless>
* Choose this project only if you have good background in Wireless!