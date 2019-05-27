### Genvägar  
[Nätverk](#network)

[Server](#server)
***  
<a id="network"/>

### Nätverk  
Router: 172.16.0.1 255.255.0.0  
Switch:
* enable
* configure terminal
* inteface vlan 1
* ip address 172.16.0.2 255.255.0.0
* no shutdown
* end

DHCP
* IP 172.16.0.3
* 172.16.0.21, 255.255.0.0, 8.8.8.8

Wifi: ViktorsVinklarUmea, 9GbE7BtzEL48h  
<a id="server"/>
### Servrar  
AD: 172.16.0.11
* Roller & Funktioner
* Rollbaserad
* AD Domain Services
* Ny skog : Viktors.Vinklar
* Stäng av DNS, lösen Admin123
* NetBIOS ViktorsV
* Pwr Shell sconfig
* Fjärrskrivbord (1)
* Nätverk (1, s)
* hantera, användare och datorer, höger-click "Nytt, Organisationsehnet" umea
* "Nytt, Grupp" Chef, Arkitekter etc.
* "Nytt, Användare", "lägg till i grupp"

Webserver: 172.16.0.12, sudo apt install apache2 openssh-sftp-server
