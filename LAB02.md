#### LAB02.1



(when the other two server are not deleted)

1\. assign ip address to pcs and routers



R1



en

conf t

hostname R1



int f0/0

ip add 192.168.1.1 255.255.255.0

no shutdown

exit



int s0/0/0

ip add 192.168.10.1 255.255.255.252

no shutdown

exit



int lo 0

ip add 1.1.1.1 255.255.255.255

no shutdown

exit



R2



en

conf t

hostname R2



int f0/0

ip add 192.168.2.1 255.255.255.0

no shutdown

exit



int s0/0/0

ip add 192.168.10.2 255.255.255.252

no shutdown

exit



int lo 0

ip add 2.2.2.2 255.255.255.255

no shutdown

exit



int s0/0/1

ip add 192.168.10.5 255.255.255.252

no shutdown



R3



en

conf t

hostname R3



int f0/0

ip add 192.168.3.1 255.255.255.0

no shutdown

exit



int s0/0/0

ip add 192.168.10.6 255.255.255.252

no shutdown

exit



int lo 0

ip add 3.3.3.3 255.255.255.255

no shutdown

exit



2\. assign ip to server 



SERVER1



fastEthernet0

ON

default gateway: 192.168.1.1

start ip add: 192.168.1.11



SERVER2



fastEthernet0

ON

default gateway: 192.168.2.1

start ip add: 192.168.2.21



SERVER3



fastEthernet0

ON

default gateway: 192.168.3.1

start ip add: 192.168.3.31



3\. ip route to each router



R1



(default route) ip route 0.0.0.0 0.0.0.0 192.168.10.2 

or ip route 0.0.0.0 0.0.0.0 s0/0/0



R2



ip route 192.168.1.0 255.255.255.0 192.168.10.1

ip  route 192.168.3.0 255.255.255.0 192.168.10.5



or ip route 192.168.1.0 255.255.255.0 s0/0/0

ip route 192.168.3.0 255.255.255.0 s0/0/1



R3



ip route 0.0.0.0 0.0.0.0 192.168.10.5

or ip route 0.0.0.0 0.0.0.0 s0/0/0





#### LAB02.2 (delete the other two server.)

there is only one server left in this LAB which represent as the HQ server



(when the non-HQ servers are deleted)



1\. put the ip-helper address of HQ server in R1



R2



ip helper-address 192.168.1.10



R3



ip helper-address 192.168.1.10





2\. add the DHCP address in each LAN to the HQ server in R1



LAN2



ON

Pool name: serverPool LAN2

default gateway: 192.168.2.1

DNS server: 0.0.0.0

start IP address: 192.168.2.21



LAN3



ON

Pool name: serverPool LAN3

default gateway: 192.168.3.1

DNS server: 0.0.0.0

start IP address: 192.168.3.31



ADD

SAVE



CHECK



