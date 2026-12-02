
| Hva                                               | Blokk / <br>tillat | Interface | Adress <br>family | Protocol  | Source                          | Destination                     | Destination<br>port                             |
| ------------------------------------------------- | ------------------ | --------- | ----------------- | --------- | ------------------------------- | ------------------------------- | ----------------------------------------------- |
| Gir admin tilgang til pfSense WebGUI              | Tillat             | OPT1      | IPv4              | TCP       | OPT1 subnets                    | OPT1 address                    | **From:** HTTPS (443) **To:** HTTPS (443)       |
| Tillat admin DNS                                  | Tillat             | OPT1      | IPv4              | TCP / UDP | OPT1 subnets                    | OPT1 address                    | **From:** DNS (53) **To:** DNS (53)             |
| Tillat utgående HTTP traffikk fra gb-web01        | Tillat             | OPT1      | IPv4              | TCP       | Address or Alias (192.168.20.3) | Any                             | **From:** HTTP (80) **To:** HTTP (80)           |
| Tillat utgående HTTPS traffikk fra gb-web01       | Tillat             | OPT1      | IPv4              | TCP       | Address or Alias (192.168.20.3) | Any                             | **From:** HTTPS (443) **To:** HTTPS (443)       |
| Tillat utgående NTP traffikk fra gb-web01         | Tillat             | OPT1      | IPv4              | UDP       | Address or Alias (192.168.20.3) | Any                             | **From:** NTP (123) **To:** NTP (123)           |
| Tillat utgående NTS-trafikk fra gb-web01          | Tillat             | OPT1      | IPv4              | TCP       | Address or Alias (192.168.20.3) | Any                             | **From:** (other) (4460) **To:** (other) (4460) |
| Tillat HTTPS fra bruker-sonen til gb-web01        | Tillat             | LAN       | IPv4              | TCP       | LAN subnets                     | Address or Alias (192.168.20.3) | **From:** HTTPS (443) **To:** HTTPS (443)       |
| Blokker trafikk fra bruker-sone til admin-sone    | Blokk              | LAN       | IPv4              | Any       | LAN subnets                     | Network (192.168.20.0)          | ---                                             |
| Blokker HTTP trafikk til pfSense fra bruker-sone  | Blokk              | LAN       | IPv4              | TCP       | LAN subnets                     | The Firewall (self)             | **From:** HTTP (80) **To:** HTTP (80)           |
| Blokker HTTPS trafikk til pfSense fra bruker-sone | Blokk              | LAN       | IPv4              | TCP       | LAN subnets                     | The Firewall (self)             | **From:** HTTPS (443) **To:** HTTPS (443)       |

*"Blokker trafikk fra bruker-sone til admin-sone" plasseres under "Tillat HTTPS fra bruker-sonen til gb-web01", slik at regelen kan være et untak til denne regelen.* 

#### Skrudd av "anti-lockout"-regler 
![[Pasted image 20261201210933.png|448]]