# List of suggested papers

Broadly speaking, our starting list contains congestion control algorithms, transport protocols, routing algorithms, network-limited application performance, and new topologies. This set of experiments provides a starting point, but we encourage you to propose experiments not on this list (with the same papers), as well as completely different papers.  We expect you to at least skim the entire list and skim a few papers before choosing.

Projects marked “?” or papers without any project ideas are open to any set of graphs or tables.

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

<a name="tcp"></a>
## TCP

<a name="routing"></a>
## Routing

<a name="application"></a>
## Application Performance

<a name="management"></a>
## Network Management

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
### 
Poincare

Paper: Poincare: a Hyperbolic Data Center Architecture (ICDCS 2012)

<a name="wireless"></a>
## Wireless
### Wireless support in Mininet
* Idea: Mininet does not have any support to model wireless network characteristics.  There is a library of channel characteristics packaged as a Python module built for simulations.  The goal of this project is to expose similar API for Mininet so you can run real applications.
* Wireless modules: <http://www.yonch.com/wireless>
* Choose this project only if you have good background in Wireless!