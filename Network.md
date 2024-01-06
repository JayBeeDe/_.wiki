<!-- markdownlint-disable MD041 -->

## OSI Layers

|Data Type|TCP/IP Layer|OSI Layer|Description|Protocols|
|---|---|---|---|---|
|Donnée|4. Application|7. Application|Joue le rôle d’interface d’accès des applications au réseau|SSH, DNS, DHCP, HTTP, SMTP, POP, IMAP, SIP, FTP, Telnet|
|Donnée|4. Application|6. Presentation|Gère le codage, le chiffrement, la conversion et la compression des données|SMB, ASCII |
|Donnée|4. Application|5. Session|Gère la communication entre 2 ordinateurs du réseau, l’inactivité... |NetBios|
|Segment (TCP) Datagram (UDP) |3. Transport|4. Transport|Gère l’empaquetage, ré-assemblage des paquets et contrôle les erreurs|TCP, UDP, DDP, ICMP|
|Paquet|2. Internet|3. Network|Gère le transport, l’adressage et le routage des paquets|IP v4 & v6, IPX de Novell, AppleTalk, CLNS/DECNet|
|Trame|1. Network|2. Datalink|Gère le transfert des trames par encodage et/ou modulation|802.3 (Ethernet), MAC|
|Bit||1. Physical|Transmission des signaux sous forme binaire|ADSL, SDSL, IEEE 1394, Bluetooth, Wifi, USB, RS-232, 100 Base T|

## Linux Network

![Linux Network](img/Linux-Network-1.png)

![Linux Network](img/Linux-Network-2.png)
