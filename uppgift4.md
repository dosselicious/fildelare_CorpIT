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
behörighetsstrukturen användas även vid åtkomst
via SMB.

Samba hanterar autentiseringen separat från Linux,
men använder Linuxanvändarens identitet vid
åtkomst till filsystemet.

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

![CorpIT i Finder](pics/smb_mac.png)

### 3.8 Funktionstest mellan macOS och Linux

En fil skapades med TextEdit på macOS och sparades
i den gemensamma katalogen via SMB.

Båda Linuxklienterna kunde läsa filen via NFS.
Filer skapades därefter från båda Linuxklienterna
och verifierades i Finder.

#### 3.8.1 Filbehörigheter och ACL

Vid kontroll av filen som skapats från macOS
upptäcktes att gruppen endast hade läsbehörighet,
trots katalogens default ACL.

Samba-konfigurationen kompletterades därför med:

    create mask = 0660
    force create mode = 0660
    directory mask = 0770
    force directory mode = 2770

Syftet var att skapa en enhetlig behörighetsstruktur
oavsett vilket protokoll som användes för att skapa
filer i den gemensamma katalogen.

Vid det senare reproducerbarhetstestet verifierades
att filer skapade via SMB och NFS fick samma
filbehörigheter (0660) och gruppägarskap (nfsshare).

### 3.9 Automatisering med Ansible

Efter att den manuella Samba-konfigurationen
verifierats automatiserades även denna med Ansible.

En separat playbook skapades för Samba:

- [samba.yml](samba.yml)

Playbooken förutsätter att nfs.yml har körts först,
eftersom den återanvänder den befintliga katalogen,
användaren och gruppen.

#### 3.9.1 Variabler och beroenden

Befintliga NFS-variabler återanvändes och
inventory.ini kompletterades med:

| Variabel | Värde |
|---|---|
| samba_workgroup | CORPIT |
| samba_share_name | CorpIT |
| samba_user | vagrant |

Projektets beroenden dokumenterades i
[requirements.yml](requirements.yml).

#### 3.9.2 Jinja2-mall

Samba-konfigurationen flyttades till en
[Jinja2-mall](templates/smb.conf.j2).

Med modulen ansible.builtin.template genereras
smb.conf med hjälp av variabler från inventory.ini.

Konfigurationen valideras med testparm innan
den installeras på servern.

Genom backup: true säkerhetskopieras den tidigare
konfigurationen när den ersätts.

#### 3.9.3 Automatisering av SELinux

Modulen community.general.sefcontext användes
för att konfigurera den beständiga säkerhetstypen
samba_share_t för den delade katalogen.

Med restorecon tillämpas säkerhetskontexten
på katalogen och dess innehåll.

Genom register och changed_when rapporteras
en förändring när restorecon rapporterar
att säkerhetskontexter har ändrats.

#### 3.9.4 Autentisering och lösenordshantering

Med pdbedit kontrolleras om Sambaanvändaren
redan finns registrerad.

Vid testning konstaterades att kommandot
returnerar returkod 255 och meddelandet
"Username not found!" när användaren saknas.

Med failed_when skiljs detta förväntade resultat
från andra fel.

Om användaren saknas efterfrågas ett lösenord
med modulen ansible.builtin.pause.

Parametrarna echo: false och no_log: true
används för att skydda lösenordet vid inmatning
och loggning.

Användaren registreras därefter med smbpasswd.

Om användaren redan finns hoppas båda dessa
moment över.

Inga Samba-lösenord lagras i Git-repot.

#### 3.9.5 Tjänstehantering och handlers

Samba aktiveras och startas med modulen
ansible.builtin.service.

En handler konfigurerades för att ladda om
Samba när konfigurationsfilen förändras.

Brandväggens status kontrolleras på samma sätt
som i NFS-playbooken. Brandväggsregler tillämpas
endast om firewalld är aktiv.

### 3.10 Verifiering

Playbooken verifierades genom upprepade körningar,
funktionstest och omstart av infrastrukturen.

#### 3.10.1 Idempotenstest

Playbooken kördes på nytt med:
```bash
    ansible-playbook -i inventory.ini samba.yml
```
Ansible rapporterade changed=0 och failed=0.

Registreringen av Sambaanvändaren och
lösenordsinmatningen hoppades över eftersom
användaren redan fanns registrerad.

Testet visade att playbooken kunde köras
upprepade gånger utan att förändra en redan
korrekt konfigurerad miljö.

#### 3.10.2 Beständighet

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

### 4.1 Resultat

* Samtliga virtuella maskiner återskapades.
* Båda playbooks kördes utan fel.
* Sambaanvändaren registrerades automatiskt.
* Servern, båda Linuxklienterna och macOS kunde skapa filer i den gemensamma katalogen.
* Båda Linuxklienterna kunde läsa samtliga testfiler.
* Samtliga testfiler fick behörighet 0660 och gruppägarskap nfsshare.
* SELinux kunde behållas i Enforcing-läge.

### 4.2 Beständighet

Efter omstart verifierades att NFS och Samba var aktiva, att båda Linuxklienterna hade monterat den gemensamma katalogen och att samtliga testfiler, filbehörigheter och SELinux-kontexter fanns kvar.

### 4.3 Idempotens efter återskapning

Efter att hela infrastrukturen återskapats
och funktionstestats kördes båda playbooks igen.
```bash
    ansible-playbook -i inventory.ini nfs.yml
    ansible-playbook -i inventory.ini samba.yml
```
Samtliga maskiner rapporterade changed=0
och failed=0.

Även återanslutning från macOS verifierades
efter omstart av infrastrukturen.

## 5. Avgränsningar

Lösningen är avsedd för en lokal laborationsmiljö.

I en produktionsmiljö skulle ytterligare
säkerhetsåtgärder behöva vidtas, bland annat
avseende brandvägg, SSH-värdnyckelverifiering
och individuell användarhantering.

Brandväggskonfigurationen har inte testats med
aktiv firewalld. Behörighetskontrollerna har
genomförts med samma användaridentitet på
samtliga system.

## 6. LLM-användning

Eftersom Samba inte behandlats under kursen
användes ChatGPT som ett omfattande tekniskt
och pedagogiskt stöd i denna uppgift.

ChatGPT bistod med konfigurationsförslag,
Ansible-kod, felsökning, förklaringar,
testmetodik och dokumentation.

Jag genomförde installationen, konfigurationen
och verifieringen i min egen laborationsmiljö
och undersökte löpande de tekniska begreppen
och resultaten.