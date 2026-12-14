Suppose my container has 2 Interface : 
eth0 : 10.10.2.2
eth1 : 10.10.1.2

Command : tc qdisc show
Output  : 
qdisc noqueue 0: dev lo root refcnt 2 
qdisc noqueue 0: dev eth0 root refcnt 2 
qdisc clsact ffff: dev eth0 parent ffff:fff1 
qdisc noqueue 0: dev eth1 root refcnt 2 
qdisc clsact ffff: dev eth1 parent ffff:fff1 

Output analysis:
1) This container has two network interfaces, eth0 and eth1 and a lo interface.
2) Both eth0 and eth1 have a clsact  (classifier/Action)qdisc attached.
3) noqueue : No traditional queuing discipline is configured. Default qdisc 
4) ffff: Special handle assigned to clsact.
5) parent ffff:fff1 Indicates the clsact attachment point

clsact provides two independent traffic interface:
1) Ingress: Packets arriving at the network interface.
2) Egress : Packets leaving the network interface.
Unlike traditional qdiscs , clsact doesn't maintain a packet queue

