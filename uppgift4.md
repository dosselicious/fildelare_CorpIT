# Uppgift 4 – Fildelning med Samba

## 1. Syfte

Att göra den befintliga NFS-resursen tillgänglig
även från macOS genom SMB-protokollet och Samba.

## 2. Arkitektur

Den befintliga servern corpit-nfs-iac används
för både NFS och Samba.

Samma katalog, /srv/nfs/shared, delas till
Linuxklienterna via NFS och till macOS via SMB.

## 3. Implementation

### 3.1 Inventering

Befintliga paket, tjänster, katalogbehörigheter,
ACL och SELinux-konfiguration kontrollerades.

Samba var inte installerat, SELinux kördes i
Enforcing-läge och firewalld var inaktiv.

### 3.2 Installation av Samba

Samba och tillhörande klientverktyg installerades med:
```bash
sudo dnf install -y samba samba-client
```
Installationen verifierades med rpm och smbd --version.
Installerad version var 4.24.5.

Tjänsten smb var ännu inte aktiverad eller startad.

### 3.3 Konfiguration av Samba

Originalkonfigurationen i /etc/samba/smb.conf
säkerhetskopierades och ersattes med en anpassad
konfiguration för CorpIT.

Skrivar- och hemkatalogdelning togs bort.

Resursen CorpIT konfigurerades med sökvägen
/srv/nfs/shared och med autentiserad läs- och
skrivåtkomst för medlemmar i gruppen nfsshare.

SMB2 angavs som lägsta tillåtna protokollversion.

Konfigurationen validerades med testparm -s
utan konfigurationsfel.

### 3.4 Autentisering

Den befintliga Linuxanvändaren vagrant registrerades
i Sambas lokala användardatabas med:

    sudo smbpasswd -a vagrant

Registreringen verifierades med pdbedit -L.

Genom att återanvända Linuxanvändaren och dess
medlemskap i nfsshare kunde den befintliga

### 3.5 SELinux och brandvägg

SELinux behölls i Enforcing-läge.

Administrationsverktyget semanage installerades
genom paketet policycoreutils-python-utils.

En beständig och katalogspecifik säkerhetskontext
konfigurerades med:

    sudo semanage fcontext -a -t samba_share_t '/srv/nfs/shared(/.*)?'

Säkerhetskontexten tillämpades med:

    sudo restorecon -Rv /srv/nfs/shared

Därefter genomfördes ett regressionstest där båda
NFS-klienterna kunde läsa befintliga filer och
skapa nya filer.

Nyskapade filer fick automatiskt säkerhetstypen
samba_share_t samt avsett gruppägarskap och
avsedda filbehörigheter.

Firewalld var inaktiv och lämnades oförändrad.

### 3.6 Start och verifiering av Samba

Samba aktiverades och startades med:

    sudo systemctl enable --now smb

Med systemctl verifierades att tjänsten var aktiv
och konfigurerad för automatisk start.

Med ss verifierades att tjänsten lyssnade på
TCP-portarna 139 och 445.

Med smbclient verifierades autentisering,
åtkomst till resursen CorpIT samt att samtliga
befintliga filer var synliga via SMB.

### 3.7 Anslutning från macOS

Anslutning till Samba-resursen genomfördes via
Finder med adressen:

    smb://192.168.56.20/CorpIT

Autentisering genomfördes med användaren vagrant
och samtliga befintliga filer blev synliga i Finder.

![CorpIT i Finder](pics/smb_macos.png)

### 3.10.2 Beständighet

Samtliga virtuella maskiner startades om med
vagrant reload.

Utan ytterligare konfiguration med Ansible
verifierades därefter att:

- NFS och Samba startades automatiskt.
- Båda NFS-klienterna monterade den delade katalogen.
- Samtliga tidigare skapade filer fanns kvar.
- macOS kunde återansluta till Samba-resursen.

## 4. Reproducerbarhetstest

För att verifiera att vår IaC-lösning var reproducerbar raderades samtliga tre Vagrant-maskiner, inklusive deras virtuella diskar.

Hela miljön återskapades därefter med följande kommandon:

```bash
vagrant destroy
vagrant up
ansible-playbook -i inventory.ini nfs.yml
ansible-playbook -i inventory.ini samba.yml
```

Ingen manuell konfiguration utfördes i de virtuella maskinerna. Det enda interaktiva konfigurationsmomentet var inmatningen av Sambaanvändarens lösenord.

## 4.1 Resultat

* Samtliga virtuella maskiner återskapades.
* Båda playbooks kördes utan fel.
* Sambaanvändaren registrerades automatiskt.
* Servern, båda Linuxklienterna och macOS kunde skapa filer i den gemensamma katalogen.
* Båda Linuxklienterna kunde läsa samtliga testfiler.
* Samtliga testfiler fick behörighet 0660 och gruppägarskap nfsshare.
* SELinux kunde behållas i Enforcing-läge.

## 4.2 Beständighet

Efter omstart verifierades att NFS och Samba var aktiva, att båda Linuxklienterna hade monterat den gemensamma katalogen och att samtliga testfiler, filbehörigheter och SELinux-kontexter fanns kvar.