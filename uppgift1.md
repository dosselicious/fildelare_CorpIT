

# Uppgift 1 – Manuell NFS-konfiguration
Jag började med att inventera miljön, och eftersom jag redan skapat ett par virtuella maskiner under kursens gång, bestämde jag mig för att klona en av dem inför denna uppgift.


## 1. Inventering av befintlig miljö
```bash
jensdossel@Dossel-M5-Pro fildelare_CorpIT % VBoxManage list vms
```
```text
"Oracle Linux" {bf0fdf5d-0d96-421c-91a7-9863cca0f6ca}
"oracle_linux_nfs_server" {fb63896c-a2c2-4294-ad42-8bcb8b2ef203}
"10_vagrant_nfs-server-iac_1796997326268_81868" {8cced9f4-ca4e-4c1f-8c58-b66d3d8d0401}
"10_vagrant_nfs-client-iac_1796997358085_87102" {eb64996f-2a1c-4ff5-a08b-43153cd28375}
"10_vagrant_nfs-server-iac_1797000415599_89527" {743cf461-eeb6-4b05-a794-c0983c6716de}
"10_vagrant_nfs-client-iac_1797000493802_6250" {62c8f6f5-06ac-4931-b968-1d1370f3dbaf}
```


## 2. Planering av infrastruktur
Jag tänker klona Oracle Linux, och rensa bort de tidigare Vagrant-maskinerna.
                                                           

```bash
jensdossel@Dossel-M5-Pro fildelare_CorpIT % vagrant global-status
```
```text
id       name           provider   state    directory   
------------------------------------------------------------------------------------------------------------------------     
7fb471c  nfs-server-iac virtualbox poweroff /Users/jensdossel/Desktop/Plugg/DBAD25/linux_intermediate_course/10_vagrant 
1ae6118  nfs-client-iac virtualbox poweroff /Users/jensdossel/Desktop/Plugg/DBAD25/linux_intermediate_course/10_vagrant 
9eb761c  nfs-server-iac virtualbox poweroff /Users/jensdossel/Desktop/Plugg/DBAD25/linux2_code_alongs/10_vagrant        
2a36b54  nfs-client-iac virtualbox poweroff /Users/jensdossel/Desktop/Plugg/DBAD25/linux2_code_alongs/10_vagrant      
 
The above shows information about all known Vagrant environments
on this machine. This data is cached and may not be completely
up-to-date (use "vagrant global-status --prune" to prune invalid
entries). To interact with any of the machines, you can go to that
directory and run Vagrant, or you can use the ID directly with
Vagrant commands from any directory. For example:
"vagrant destroy 1a2b3c4d"
```
```bash
vagrant destroy 7fb471c
vagrant destroy 1ae6118
vagrant destroy 9eb761c
vagrant destroy 2a36b54
```

## 3. Kloning av virtuella maskiner
Jag klonar Oracle Linux och ger den namnet corpit-nfs
```bash
jensdossel@Dossel-M5-Pro fildelare_CorpIT % VBoxManage clonevm "Oracle Linux" \
  --name="corpit-nfs" \
  --basefolder="$HOME/VirtualBox VMs/CorpIT" \
  --mode=machine \
  --register
```
```text
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Machine has been successfully cloned as "corpit-nfs"
```
Jag kontrollerar minne och CPU.

```bash
jensdossel@Dossel-M5-Pro fildelare_CorpIT % VBoxManage showvminfo "corpit-nfs" | grep -E "^(Name:|UUID:|Config file:|Memory size:|Number of CPUs:|State:|NIC [12]:)"
```
```text
Name:                        corpit-nfs
UUID:                        15c556fc-39fc-40b8-a5a5-0b592170ebc9
Config file:                 /Users/jensdossel/VirtualBox VMs/CorpIT/corpit-nfs/corpit-nfs.vbox
Memory size:                 4611MB
Number of CPUs:              4
State:                       powered off (since 2026-12-07T15:35:24.000000000)
NIC 1:                       MAC: 080027F9C3F8, Attachment: Bridged Interface 'en8: AX88179B', Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       disabled
```
Jag ställer ner minne och CPU så att maskinen inte blir onödigt krävande.
```bash
jensdossel@Dossel-M5-Pro fildelare_CorpIT % VBoxManage modifyvm "corpit-nfs" \
  --memory=2048 \
  --cpus=1
  ```
Kontrollerar:
```bash
jensdossel@Dossel-M5-Pro fildelare_CorpIT % VBoxManage showvminfo "corpit-nfs" | grep -E "^(Memory size:|Number of CPUs:)"
```
```text
Memory size:                 2048MB
Number of CPUs:              1
```
Därefter klonar jag den nya maskinen och skapar första klienten.
```bash
VBoxManage clonevm "corpit-nfs" \
  --name="corpit-client1" \
  --basefolder="$HOME/VirtualBox VMs/CorpIT" \
  --mode=machine \
  --register
  ```
  ```text
  0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Machine has been successfully cloned as "corpit-client1"
```
Ställer därefter ned minnet.
```bash
VBoxManage modifyvm "corpit-client1" --memory=1024
```
Och skapar sedan den andra klienten genom att klona den korrekt konfigurerade första.
```bash
VBoxManage clonevm "corpit-client1" \
  --name="corpit-client2" \
  --basefolder="$HOME/VirtualBox VMs/CorpIT" \
  --mode=machine \
  --register
  ```
  ```text
  0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Machine has been successfully cloned as "corpit-client2"
```
Kontrollerar sedan maskinerna med en for-loop för att få samtligas information på en gång.
```bash
for vm in corpit-nfs corpit-client1 corpit-client2; do
  VBoxManage showvminfo "$vm" | grep -E "^(Name:|UUID:|Memory size:|Number of CPUs:|State:|NIC [12]:)"
  echo
done
```
```text
Name:                        corpit-nfs
UUID:                        15c556fc-39fc-40b8-a5a5-0b592170ebc9
Memory size:                 2048MB
Number of CPUs:              1
State:                       powered off (since 2026-12-07T15:35:24.000000000)
NIC 1:                       MAC: 080027F9C3F8, Attachment: Bridged Interface 'en8: AX88179B', Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       disabled

Name:                        corpit-client1
UUID:                        18bcf710-159a-43be-98fd-a7199c0564bd
Memory size:                 1024MB
Number of CPUs:              1
State:                       powered off (since 2026-12-07T15:35:24.000000000)
NIC 1:                       MAC: 080027FBBF30, Attachment: Bridged Interface 'en8: AX88179B', Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       disabled

Name:                        corpit-client2
UUID:                        67c2d28c-082b-4c63-a484-520fa442a817
Memory size:                 1024MB
Number of CPUs:              1
State:                       powered off (since 2026-12-07T15:35:24.000000000)
NIC 1:                       MAC: 080027DF2227, Attachment: Bridged Interface 'en8: AX88179B', Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       disabled
```

## 4. Nätverkskonfiguration
De klonade maskinerna har ärvt ursprungsmaskinens nätverkskonfiguration, Bridged, vilket innebär att de ansluts direkt till det fysiska nätverket via värddatorns nätverkskort och tilldelas då egna ip-adresser. 

Genom att istället växla till NAT minskar vi beroendet av det fysiska nätverket och risken för adresskonflikter vid byte av nätverksmiljö. Vi behåller samtidigt möjligheten att kommunicera med internet.

Vi lägger även till Host-only för intern kommunikation, där vi själva kan kontrollera den statiska IP-adresseringen för att uppfylla projektets krav på fildelning mellan maskinerna.

Vi använder åter en For-loop för att ändra alla tre maskiner på en gång.
```bash
for vm in corpit-nfs corpit-client1 corpit-client2; do
  VBoxManage modifyvm "$vm" --nic1=nat
done
```
och kontrollerar
```bash
for vm in corpit-nfs corpit-client1 corpit-client2; do
  VBoxManage showvminfo "$vm" | grep -E "^(Name:|NIC 1:)"
  echo
done
```
```text
Name:                        corpit-nfs
NIC 1:                       MAC: 080027F9C3F8, Attachment: NAT, Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none

Name:                        corpit-client1
NIC 1:                       MAC: 080027FBBF30, Attachment: NAT, Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none

Name:                        corpit-client2
NIC 1:                       MAC: 080027DF2227, Attachment: NAT, Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
```
Efter att ha kontrollerat det befintliga nätverket, skapar vi ett Host-Only-nät för maskinernas interna kommunikation.
Vi valde nätverket 192.168.57.0/24 för att undvika överlappning med befintliga fysiska nätverk och det virtuella nätverk som tidigare skapats av Vagrant.
```bash
VBoxManage hostonlynet add \
  --name=corpit-net \
  --netmask=255.255.255.0 \
  --lower-ip=192.168.57.1 \
  --upper-ip=192.168.57.254 \
  --enable
  ```
  och kontrollerar
  ```bash
  VBoxManage list hostonlynets
  ```
  ```text
Name:            corpit-net
GUID:            4f02b977-7f94-4f46-bc91-9c8bbc43cc09

State:           Enabled
NetworkMask:     255.255.255.0
LowerIP:         192.168.57.1
UpperIP:         192.168.57.254
VBoxNetworkName: hostonly-corpit-net
```
Sedan skapar vi det andra virtuella nätverkskortet per maskin för den interna kommunikationen.
I enlighet med lärarens instruktioner för ARM-baserade Macar väljer vi Virtio för det andra nätverkskortet. Virtio är ett paravirtualiserat nätverksgränssnitt som minskar behovet av hårdvaruemulering. Genom att använda Virtio redan i den manuella konfigurationen eftersträvar vi även en enhetlig nätverksarkitektur inför den kommande automatiseringen med Vagrant och Ansible.
```bash
for vm in corpit-nfs corpit-client1 corpit-client2; do
  VBoxManage modifyvm "$vm" \
    --nic2=hostonlynet \
    --host-only-net2=corpit-net \
    --nic-type2=virtio \
    --cable-connected2=on
done
```
och verifierar alla tre maskinerna med For-loopen
```bash
for vm in corpit-nfs corpit-client1 corpit-client2; do
  VBoxManage showvminfo "$vm" | grep -E "^(Name:|NIC [12]:)"
  echo
done
```
```text
Name:                        corpit-nfs
NIC 1:                       MAC: 080027F9C3F8, Attachment: NAT, Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       MAC: 080027C6AE13, Attachment: Host Only Network 'corpit-net', Cable connected: on, Trace: off (file: none), Type: virtio, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none

Name:                        corpit-client1
NIC 1:                       MAC: 080027FBBF30, Attachment: NAT, Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       MAC: 08002778AE75, Attachment: Host Only Network 'corpit-net', Cable connected: on, Trace: off (file: none), Type: virtio, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none

Name:                        corpit-client2
NIC 1:                       MAC: 080027DF2227, Attachment: NAT, Cable connected: on, Trace: off (file: none), Type: 82540EM, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
NIC 2:                       MAC: 0800270EE268, Attachment: Host Only Network 'corpit-net', Cable connected: on, Trace: off (file: none), Type: virtio, Reported speed: 0 Mbps, Boot priority: 0, Promisc Policy: deny, Bandwidth group: none
```
Samtliga maskiner har nu, på pappret, korrekt nätverkskonfiguration. Nu återstår att testa att starta upp dem och kontrollera.

Efter uppstart av servern konstaterades att båda nätverkskorten identifierats korrekt av Oracle Linux. NAT-gränssnittet enp0s8 hade automatiskt tilldelats en IP-adress via DHCP, medan Host-only-gränssnittet enp0s9 ännu saknade IP-konfiguration.

*Jag märkte här att dokumentationen riskerar att bli extremt omfattande, och kommer framöver försöka sammanfatta utan att förlora kontext...*

Servern hade ärvt ursprungsmaskinens värdnamn, vilket ändrades med följande kommando:
```bash
sudo hostnamectl set-hostname corpit-nfs
```
Sedan skapades och aktiverades serverns nätverksprofil med hjälp av nmcli, där en statisk IP-adress tilldelades nätverksgränssnittet. Jag använde därefter Macen för att pinga servern och verifiera att konfigurationen fungerade. Efter lyckat test upprepades proceduren på klienterna.

Exempel från klient 1:

```bash
nmcli device status

sudo nmcli connection add \
  type ethernet \
  ifname enp0s9 \
  con-name corpit-internal \
  ipv4.method manual \
  ipv4.addresses 192.168.57.21/24 \
  ipv4.never-default yes \
  ipv6.method disabled \
  connection.autoconnect yes

sudo nmcli connection up corpit-internal
```

På de andra maskinerna användes samma kommandon med respektive IP-adress.
| Värdnamn | Statisk IP-adress |
|---|---|
| corpit-nfs | 192.168.57.20/24 |
| corpit-client1 | 192.168.57.21/24 |
| corpit-client2 | 192.168.57.22/24 |

### Fjärradministration via SSH

För att förenkla administrationen av NFS-servern upprättades en SSH-anslutning från värddatorn (Mac) via Host-only-nätverket:
```bash
ssh jdossel@192.168.57.20
```
Serverns SSH-fingeravtryck kontrollerades före anslutningen. Efter inloggning verifierades serverns identitet med kommandot hostname.
För smidig hantering skapade jag även SSH-anslutning till klienterna.
## 5. Konfiguration av NFS-server
### Rensa ärvd NFS-konfiguration
* nfs-utils var redan  installerat.
* En ärvd NFS-montering identifierades i /etc/fstab.
* Automount stoppades, en säkerhetskopia skapades och den gamla posten avlägsnades.
* Konfigurationen verifierades med sudo findmnt --verify.
### Användargrupp

Gruppen `nfsusers` med GID 2000 hade ärvts vid kloningen.
Gruppen återanvändes och döptes om till `nfsshare` för att
följa lärarens namnkonvention.

```bash
sudo groupmod -n nfsshare nfsusers
```
Sedan skapades och konfigurerades den delade foldern.
```bash
sudo mkdir -p /srv/nfs/shared
```
Vi tilldelar ägarskap så att gruppen nfsshare kommer åt den.
```bash
sudo chown root:nfsshare /srv/nfs/shared
```
Vi tilldelar rättigheterna. 
| Position          | Värde | Betydelse                 |
| :---------------- | :---- | :------------------------ |
| Specialbehörighet | 2     | Setgid                    |
| Ägare             | 7     | Läsa, skriva och exekvera |
| Grupp             | 7     | Läsa, skriva och exekvera |
| Övriga            | 0     | Ingen åtkomst             |
```bash
sudo chmod 2770 /srv/nfs/shared
```
För att göra även nya filer skrivbara för gruppen konfigurerar vi ACL för att styra filbehörigheter mer detaljerat än chmod.
Först öppnar vi foldern för gruppen i allmänhet. 
```bash
sudo setfacl -m g:nfsshare:rwx /srv/nfs/shared
```
Sedan säkerställer vi att nya objekt ärver gruppens behörigheter.
```bash
sudo setfacl -d -m g:nfsshare:rwx /srv/nfs/shared
```
Efter detta editerar vi serverns etc/exports som styr vilka kataloger som delas ut, vilka klienter som får ansluta och vilka exportalternativ som gäller.
```text
/srv/nfs/shared 192.168.57.21(rw,sync,no_subtree_check) 192.168.57.22(rw,sync,no_subtree_check)
```
| Parameter        | Funktion                                                                       |
| :--------------- | :----------------------------------------------------------------------------- |
| /srv/nfs/shared  | Katalogen som exporteras.                                                      |
| 192.168.57.21    | Tillåter klient 1.                                                             |
| 192.168.57.22    | Tillåter klient 2.                                                             |
| rw               | Tillåter läsning och skrivning, förutsatt tillräckliga filbehörigheter.        |
| sync             | Servern bekräftar skrivningar först när ändringarna lagrats beständigt.        |
| no_subtree_check | Inaktiverar kontrollen av att filer ligger inom det exporterade katalogträdet. |

Vi startar sedan tjänsten.
```bash
sudo systemctl enable --now nfs-server
```
| Parameter  | Funktion                                                      |
| :--------- | :------------------------------------------------------------ |
| systemctl  | Hanterar systemd-tjänster.                                    |
| enable     | Konfigurerar tjänsten att starta automatiskt vid systemstart. |
| --now      | Startar även tjänsten omedelbart.                             |
| nfs-server | Tjänsten som ska hanteras.                                    |

Efter detta kör vi programmet exportfs för att läsa in export-, eller delnings-, inställningarna.
```bash
 sudo exportfs -ra
 ```

 ### Brandvägg
Vi måste ställa in serverns brandvägg så att den tillåter fildelningen.
```bash
sudo firewall-cmd --permanent --add-service=nfs
```
I korthet öppnar jag med root-behörighet kommandot ovan för att permanent öppna brandväggen för NFS.
Laddar sedan om den för att akrivera regeln.
```bash
sudo firewall-cmd --reload
```
Och kollar att den är permanent
```bash
sudo firewall-cmd --permanent --query-service=nfs
```
```text
yes
```



Vi har nu tre separata behörighetsnivåer:
| Nivå      | Konfiguration     | Fråga som besvaras                                 |
| :-------- | :---------------- | :------------------------------------------------- |
| Brandvägg | firewalld         | Får nätverkstrafiken komma fram till NFS-tjänsten? |
| NFS       | /etc/exports      | Vilka klienter får montera katalogen?              |
| Filsystem | chmod, chown, ACL | Vad får användarna göra med katalogen och filerna? |

## 6. Konfiguration av NFS-klienter

Båda klienterna hade ärvt samma NFS-konfiguration som servern.
Den gamla monteringen avlägsnades och gruppen `nfsusers` döptes
om till `nfsshare`, med bibehållet GID 2000.

### Montering

På båda klienterna skapades en monteringspunkt.

```bash
sudo mkdir -p /mnt/nfs_shared
```

Därefter monterades serverns delade katalog.

```bash
sudo mount -t nfs 192.168.57.20:/srv/nfs/shared /mnt/nfs_shared
```

Monteringen verifierades med `findmnt`, som även visade att
NFS version 4.2 används.

### Permanent montering

För att automatiskt montera katalogen vid systemstart
lades följande rad till i `/etc/fstab`.

```text
192.168.57.20:/srv/nfs/shared /mnt/nfs_shared nfs defaults,_netdev 0 0
```

Konfigurationen verifierades med:

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
```

På klient 2 upptäcktes ett syntaxfel i `/etc/fstab`.
Felet korrigerades och konfigurationen verifierades på nytt.

## 7. Verifiering av fildelning

### Skapa och flytta filer

På samtliga tre maskiner skapades en fil direkt i den delade
katalogen och ytterligare en fil som flyttades dit från
användarens hemkatalog.

Därefter kontrollerades filernas innehåll, ägarskap och
behörigheter med `ls -l`, `cat` och `getfacl`.

| Test | Server | Klient 1 | Klient 2 |
|---|:---:|:---:|:---:|
| Skapa fil | OK | OK | OK |
| Flytta fil | OK | OK | OK |
| Läsa samtliga sex filer | OK | OK | OK |

Filer som skapades direkt i katalogen ärvde gruppen
`nfsshare` och behörigheten 660. De flyttade filerna
behöll däremot gruppen `jdossel` och behörigheten 644.

Användaren `jdossel` var redan medlem i gruppen sedan tidigare.
Medlemskapet följde med vid kloningen och behölls när gruppen
döptes om. Det kontrollerades med:

```bash
id jdossel
```
Filen `client1.txt` skapades på klient 1:

![Filen på klient 1](pics/klientfil.png)

Samma fil är tillgänglig på servern:

![Samma fil på servern](pics/serverfil.png)


### Verifiering efter omstart

Som avslutande kvalitetssäkring startades samtliga
tre maskiner om.

| Kontrollpunkt | Resultat |
|---|---|
| NFS-tjänsten startar automatiskt | OK |
| Exportkonfigurationen bevarad | OK |
| Brandväggsregeln aktiv | OK |
| Automatisk montering på klient 1 | OK |
| Automatisk montering på klient 2 | OK |
| Samtliga sex filer bevarade | OK |

Den manuella NFS-konfigurationen är därmed färdig
och verifierad.