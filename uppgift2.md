# Uppgift 2 – Vagrant

## Syfte

Att automatisera skapandet av tre virtuella maskiner motsvarande grundinfrastrukturen i uppgift 1 med hjälp av Vagrant.

## Förutsättningar

* macOS med Apple Silicon
* VirtualBox 7.2.22
* Vagrant 2.4.9
* Vagrant-box: oraclelinux/10-aarch64

VirtualBox och Vagrant fanns sedan tidigare installerade på värdmaskinen.

## 1. Infrastruktur

Samtliga maskiner konfigurerades med 1024 MB RAM, en CPU och två nätverkskort.

| Maskin | Roll	| Privat IP-adress |
|---|---|---|
| corpit-nfs-iac | NFS-server | 192.168.56.20 |
| corpit-client1-iac | NFS-klient | 192.168.56.21 |
| corpit-client2-iac | NFS-klient |	192.168.56.22 |

NAT används för extern kommunikation och ett privat nätverk för kommunikation mellan maskinerna.

## 2. Vagrantfile

Med utgångspunkt i lärarens Vagrantfile skapade jag en egen konfiguration, anpassad för tre virtuella maskiner.

Se [Vagrantfile](Vagrantfile).

VirtualBox standardkatalog ändrades tillfälligt för att placera de virtuella maskinerna på datorns interna SSD.

## 3. Skapande av virtuella maskiner

Konfigurationen validerades och maskinerna skapades med följande kommandon:
```bash
vagrant validate
vagrant up
vagrant status
```

Vagrant hanterade automatiskt skapandet av maskinerna, nätverkskonfiguration, värdnamn, portvidarebefordran och SSH-autentisering.

Anslutning till respektive maskin:
```bash
vagrant ssh corpit-nfs-iac
vagrant ssh corpit-client1-iac
vagrant ssh corpit-client2-iac
```

## 4. Verifiering

Följande kommandon användes för att verifiera konfigurationen inuti Linux:
```bash
hostname
ip -br addr
ip route
nproc
free -m
```

Nätverkskommunikationen verifierades med ping och extern HTTPS-kommunikation med curl.

CPU- och minnestilldelningen verifierades även med VBoxManage showvminfo.

| Kontroll | Server |	Klient 1 |	Klient 2 |
|---|---|---|---|
| Värdnamn	| OK	| OK	| OK |
| IP-adress |	OK |	OK |	OK |
| SSH |	OK | OK	| OK |
| Intern kommunikation | OK | OK | OK |
| Internetåtkomst |	OK |	OK |	OK |
| CPU och RAM |	OK |	OK |	OK |

## 5. Resultat

Tre fungerande virtuella maskiner skapades och verifierades utan några manuella konfigurationsändringar inuti Linux.

Infrastrukturen är därmed förberedd för automatiserad NFS-konfiguration med Ansible i uppgift 3.