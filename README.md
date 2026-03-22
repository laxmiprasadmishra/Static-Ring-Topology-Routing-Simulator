## **Static Ring-Topology Routing Simulator (C Language)**

This repository provides a lightweight C-based demonstration of **Static Routing** within a controlled network environment. The project simulates how data packets navigate a fixed ring topology, focusing on IP validation and deterministic pathing.

### **Core Network Architecture**
The simulation operates under a set of rigid, high-performance assumptions:
* **Topology:** 4 routers interconnected in a consistent **Ring Topology**.
* **Persistence:** The network is static; once the node-to-router mapping is established, the infrastructure remains fixed.
* **Immutable Addressing:** IP addresses assigned to nodes are persistent, allowing for pre-defined routing tables without the need for dynamic protocols like OSPF or BGP.



### **Technical Breakdown**

#### **1. Data Structures**
The code utilizes custom structures to represent the physical and logical layers of the network:
* **`RouterConfig` (formerly `a`):** A primary array of structures where each element represents a router and its associated 2D array of connected node IP addresses.
* **`NetworkMesh` (formerly `n`):** A $16 \times 16$ integer matrix representing the physical connectivity and weights of the network.
* **`NodeRegistry` (formerly `num`):** A tracking array that stores the specific number of active host nodes per router.
* **`IPBuffer` & `RouteCache` (formerly `sc`/`sd`):** Dynamic character pointers used for real-time IP manipulation and storing intermediate hop data during the routing process.

#### **2. Functional Logic**
The system is built on modular logic for robust packet handling:
* **IP Validation Suite:** A multi-stage validation process (`validate_ip` and `validate_number`) that ensures all input strings conform to standard IPv4 dot-decimal notation.
* **String Processing:** A custom `concat` implementation optimized for joining network segments and path strings without overhead.
* **Static Pathing:** Logic designed to determine the most efficient route through the 4-router ring based on the static lookup table.

