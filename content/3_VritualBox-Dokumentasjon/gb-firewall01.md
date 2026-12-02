#### 1. Ressurser ([[Ressursliste]])
**gb-firewall01** trenger kun 1GB minne (RAM), 1 vCPU og 8GB disk. 
![[Pasted image 20261130143138.png|457]]
#### 2. Adaptorer 
##### Adapter 1 (em0) (WAN)
![[Pasted image 20261130145624.png|417]]
##### Adapter 2 (em1) (LAN)
Adapter for bruker-subnettet. 
![[Pasted image 20261130145632.png|416]]
##### Adapter 3 (em2) (OPT1)
Adapter for admin-subnettet. 
![[Pasted image 20261130145640.png|415]]
#### 3. Satt interfaces og IP-adresser 
##### 1. 
Knyttet WAN, LAN og OPT1 med em0, em1 og em2. 
##### 2. 
Gitt LAN og OPT1 IPv4 adresse og IPv4 DHCP-scope. 