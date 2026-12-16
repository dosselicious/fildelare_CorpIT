# Uppgift 3 – Ansible

## 1. Förberedelser

De tre virtuella maskiner som skapades med Vagrant i uppgift 2
ska nu konfigureras automatiskt med Ansible.

Macen fungerar som control node och de tre virtuella
maskinerna som managed nodes.

Ansible och samlingen ansible.posix fanns redan installerade.

## 2. Inventory

Jag skapade [inventory.ini](inventory.ini) och delade in
maskinerna i två grupper:

| Grupp | Maskin | IP-adress |
|---|---|---|
| nfs_server | corpit-nfs-iac | 192.168.56.20 |
| nfs_clients | corpit-client1-iac | 192.168.56.21 |
| nfs_clients | corpit-client2-iac | 192.168.56.22 |

Ansible använder användaren vagrant och de privata
SSH-nycklar som Vagrant genererat för respektive maskin.

Till skillnad från lärarens inventory anges även vilken
Python-tolk Ansible ska använda på maskinerna:

```ini
ansible_python_interpreter=/usr/bin/python3.12
```

Raden är valfri, eftersom Ansible kan hitta Python
automatiskt. Med en fast sökväg används alltid samma
version, och Ansibles varning om automatiskt vald
Python-tolk undviks. Nackdelen är att sökvägen måste
uppdateras om Python-versionen byts ut.

Gruppindelningen verifierades med:
```bash
    ansible-inventory -i inventory.ini --graph
```
## 3. Kommunikation och behörigheter

Kommunikationen testades med:
```bash
    ansible all -i inventory.ini -m ansible.builtin.ping
```
Det första försöket misslyckades på grund av SSH:s
verifiering av värdnycklar.

Jag använde därefter lärarens lösning med
StrictHostKeyChecking=no och UserKnownHostsFile=/dev/null.

Samtliga tre maskiner svarade därefter med pong.

Administrativa rättigheter verifierades med:
```bash
    ansible all -i inventory.ini -b -m ansible.builtin.command -a "whoami"
```
Samtliga maskiner svarade root.

## 4. Playbook

Min playbook [nfs.yml](nfs.yml) bygger på
[lärarens playbook](https://github.com/AIgineerAB/linux_intermediate_course/blob/main/11_ansible/nfs.yml)
från kursrepot linux_intermediate_course.
Jag byggde upp den successivt, ett moment i taget.

Jag anpassade lärarens lösning genom att:

- konfigurera två klienter istället för en
- begränsa exporten till båda klienternas IP-adresser
- läsa om systemd när monteringen förändras

Playbooken kontrollerades med följande parametrar:

| Parameter | Funktion |
|---|---|
| --syntax-check | Kontrollerar syntaxen |
| --list-hosts | Visar vilka maskiner som berörs |
| --list-tasks | Visar vilka arbetsmoment som ska utföras |
| --check | Simulerar konfigurationsändringar |

## 5. Konfiguration av NFS-servern

### 5.1 Paketinstallation

Paketen nfs-utils och acl installerades med modulen
ansible.builtin.dnf och state: present.

Playbooken kördes först i check mode och därefter
i normalt läge.

### 5.2 Gemensamma variabler

För att separera konfigurationsvärden från playbookens
logik definierades följande variabler i inventory.ini:

| Variabel | Värde |
|---|---|
| nfs_server_ip | 192.168.56.20 |
| nfs_export_path | /srv/nfs/shared |
| nfs_mount_path | /mnt/nfs_shared |
| nfs_gid | 2000 |
| nfs_group | nfsshare |


### 5.3 Gemensam NFS-grupp

Gruppen nfsshare med GID 2000 konfigurerades med
modulen ansible.builtin.group.

Gruppen verifierades med:

    ansible nfs_server -i inventory.ini -m ansible.builtin.command -a "getent group nfsshare"

Resultat: nfsshare:x:2000:

Vid upprepad körning av playbooken rapporterades changed=0
och failed=0, vilket visar att det önskade tillståndet
redan var uppfyllt.

### 5.4 Gruppmedlemskap

Användaren vagrant lades till i gruppen nfsshare med
modulen ansible.builtin.user.

Parametern append: true säkerställer att användarens
befintliga gruppmedlemskap bevaras.

Gruppmedlemskapet verifierades med getent group nfsshare.

### 5.5 Delad katalog

Katalogen /srv/nfs/shared skapades med modulen
ansible.builtin.file.

Katalogen tilldelades ägaren root, gruppen nfsshare
och rättigheterna 2770.

Setgid säkerställer att nya filer och underkataloger
ärver katalogens grupp.

Konfigurationen verifierades med ls -ld /srv/nfs/shared.

### 5.6 ACL

Access Control Lists konfigurerades med modulen
ansible.posix.acl.

Gruppen nfsshare tilldelades rättigheterna rwx.
Default ACL konfigurerades för att nya filer och
underkataloger ska ärva gruppens rättigheter,
inom ramen för de rättigheter som begärs vid skapandet.

Konfigurationen verifierades med getfacl /srv/nfs/shared.

### 5.7 NFS-export

Exportkonfigurationen i /etc/exports hanterades med
modulen ansible.builtin.lineinfile.

Lärarens playbook anpassades för två klienter istället
för en genom att definiera två separata klientvariabler
i inventory.ini.

Åtkomsten begränsades därmed till de två avsedda
klienternas IP-adresser.

### 5.8 Handlers och notify

En handler konfigurerades för att läsa in NFS-exporterna
med kommandot exportfs -ra.

Genom notify aktiveras handlern när Ansible förändrar
exportkonfigurationen. Onödiga omläsningar undviks
därmed när konfigurationen är oförändrad.

### 5.9 NFS-tjänsten

NFS-tjänsten aktiverades med modulen ansible.builtin.service.

Parametrarna state: started och enabled: true säkerställer
att tjänsten är aktiv och startar automatiskt vid systemstart.

Konfigurationen verifierades med:

- systemctl is-active nfs-server
- systemctl is-enabled nfs-server
- exportfs -v

Samtliga kontroller gav förväntat resultat.
Båda klienternas IP-adresser återfanns i de aktiva exporterna.

### 5.10 Brandvägg

Brandväggens status kontrollerades med systemctl is-active
firewalld och resultatet sparades med register.

Med when utförs brandväggskonfigurationen endast om
firewalld är aktiv.

Vid verifieringen konstaterades att firewalld var
installerad men inaktiv. Ansible hoppade därför över
brandväggskonfigurationen enligt lärarens playbook.

## 6. Konfiguration av NFS-klienterna

### 6.1 Paketinstallation

En andra play lades till i nfs.yml med nfs_clients
som målgrupp.

Paketet nfs-utils installerades på båda klienterna
med modulen ansible.builtin.dnf.

Samma konfiguration kunde därmed appliceras på båda
klienterna utan duplicering av kod.

Installationen verifierades med rpm -q nfs-utils.

### 6.2 Monteringspunkt

Monteringspunkten /mnt/nfs_shared skapades på båda
klienterna med modulen ansible.builtin.file.

Sökvägen hämtades från variabeln nfs_mount_path
i inventory.ini.

Katalogernas existens verifierades med ls -ld.

### 6.3 Montering av NFS-resursen

Modulen ansible.posix.mount användes för att montera
NFS-resursen och konfigurera permanent montering i
/etc/fstab på båda klienterna.

Vid verifiering med findmnt --verify upptäcktes att
systemd inte hade läst in den nya konfigurationen.

Playbooken kompletterades därför med en villkorsstyrd
omläsning av systemd.

Efter omläsningen verifierades båda klienternas
fstab utan fel eller varningar.

### 6.4 Gemensam NFS-grupp

Gruppen nfsshare skapades på båda klienterna med
modulen ansible.builtin.group.

Genom gemensamma variabler i inventory.ini tilldelades
gruppen samma GID (2000) på samtliga tre maskiner.

Gruppens existens och GID verifierades med getent group.

### 6.5 Gruppmedlemskap

Användaren vagrant lades till i gruppen nfsshare på
båda klienterna med modulen ansible.builtin.user.

Med append: true bevarades användarens befintliga
gruppmedlemskap.

Gruppmedlemskapet verifierades med getent group
på samtliga tre maskiner.

## 7. Funktionstest

Med Ansible skapades textfiler med respektive maskins
värdnamn som innehåll på servern och båda klienterna.

Modulen ansible.builtin.shell användes för att skapa
filerna.

Med ls -l och cat verifierades att samtliga tre
maskiner kunde se och läsa samtliga filer.

Även filernas gruppägarskap och behörigheter
överensstämde med den avsedda konfigurationen.

## 8. Idempotenstest

Hela playbooken exekverades på nytt mot den
färdigkonfigurerade miljön.

Samtliga tre maskiner rapporterade changed=0
och failed=0.

Villkorsstyrda moment för brandvägg och omläsning
av systemd skippades eftersom villkoren inte
var uppfyllda.

Testet visade att playbooken kunde köras upprepade
gånger utan att förändra en redan korrekt
konfigurerad miljö.

## 9. Omstartstest

Servern och klienterna startades om med vagrant reload.

Med findmnt verifierades att NFS-resursen monterades
automatiskt på båda klienterna.

Med cat verifierades att samtliga tidigare skapade
filer och deras innehåll fortfarande var tillgängliga.

Ingen ny konfiguration med Ansible behövdes.

