Benjamin Coombe
1/14/2026
Professor Gillen 
SEC-480

Intro to Hypervisors
	To support our requirement of 100 virtual machines and 100 containers, we should implement a 3-node cluster using server-grade hardware. Utilizing a cluster rather than a single host mitigates the risk of a single point of failure; if one node suffers a hardware fault, the remaining hosts automatically redistribute the workload. For the compute layer, dual-socket 2U servers (such as the Dell PowerEdge R740) are recommended. These should be equipped with CPUs supporting hardware-assisted virtualization (Intel VT-x or AMD-V). To maintain performance across 200 total workloads, each node requires approximately 512GB of DDR4 ECC RAM to ensure sufficient memory overhead for guest operating systems and application-level caching.

The storage subsystem must be designed to handle the high inputs and outputs demanded by simultaneous VM boot cycles and developer operations. For this reason, All-Flash storage using enterprise SSDs is mandatory for primary workloads, as traditional HDDs lack the throughput to prevent I/O wait bottlenecks in a dense virtualization environment. Networking should consist of dual-port 10GbE SFP+ NICs to provide a high-bandwidth backplane for storage and VM migration, supplemented by multiple 1GbE ports for out-of-band management and lower-priority traffic.

When evaluating hypervisor options, Proxmox VE and VMware vSphere offer distinct paths. VMware is the enterprise standard, providing a highly polished ecosystem, though its recent shift to a subscription model has significantly increased the total cost of ownership . For a medium-sized firm focused on Linux workloads, Proxmox VE is the superior choice. It is a Debian-based, Type-1 hypervisor that natively supports KVM for virtual machines and LXC for containers. This native container support is critical for our requirement of 100 containers, as it allows them to run with near-bare-metal performance without the resource overhead of nested virtualization required by VMware.

The network architecture must utilize VLAN segmentation to ensure security and prevent traffic congestion. A dedicated Storage VLAN should be configured with Jumbo Frames (MTU 9000) to optimize throughput for protocols like iSCSI or NFS. Additionally, separate VLANs should be established for Management and Production traffic to maintain a strict security posture.

Amazon Web Services. “What’s the difference between Type 1 and Type 2 hypervisors?” Amazon Web Services, Inc., aws.amazon.com/compare/the-difference-between-type-1-and-type-2-hypervisors. Accessed 20 Jan. 2026.
Genderbee. “SSD or HDD for Server.” Server Fault, 4 Oct. 2019, serverfault.com/questions/986772/ssd-or-hdd-for-server. Accessed 20 Jan. 2026.
Lee, Brandon. “Proxmox Vs. VMware.” Hornetsecurity – Next-Gen Microsoft 365 Security, 3 Nov. 2025, www.hornetsecurity.com/en/blog/proxmox-vs-vmware. Accessed 20 Jan. 2026.