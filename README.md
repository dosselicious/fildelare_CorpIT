# Fildelaren – CorpIT

Laborationsprojekt inom Linux Intermediate, Databasadministratör, Nackademin.

## Syfte

CorpIT behöver en central fildelningslösning där användare på olika operativsystem kan arbeta mot en gemensam katalog.

Projektet genomfördes först genom manuell konfiguration av virtuella maskiner och NFS. Därefter automatiserades infrastrukturen med Vagrant och Ansible samt kompletterades med Samba för åtkomst från macOS.

## Resultat

Projektet resulterade i en fungerande och reproducerbar fildelningslösning med:

- En Linuxserver och två Linuxklienter.
- Gemensam fildelning via NFS och SMB.
- Automatiserad infrastruktur med Vagrant.
- Automatiserad konfiguration med Ansible.
- Gemensam behörighetsstruktur med grupper och ACL.
- SELinux i Enforcing-läge.
- Verifierad idempotens, beständighet och reproducerbarhet.

## Arkitektur

Den automatiserade miljön består av följande maskiner:

| Maskin | Roll | IP-adress |
|---|---|---|
| corpit-nfs-iac | NFS- och Sambaserver | 192.168.56.20 |
| corpit-client1-iac | NFS-klient | 192.168.56.21 |
| corpit-client2-iac | NFS-klient | 192.168.56.22 |
| macOS | SMB-klient och värdmaskin | 192.168.56.1 |

```mermaid
flowchart TD
    Mac["macOS – värdmaskin"]
    Server["CorpIT Server<br/>192.168.56.20"]
    Share["/srv/nfs/shared"]
    Client1["Linuxklient 1<br/>192.168.56.21"]
    Client2["Linuxklient 2<br/>192.168.56.22"]

    Mac -->|SMB| Server
    Client1 -->|NFS| Server
    Client2 -->|NFS| Server
    Server --> Share
```

Samtliga klienter arbetar mot samma katalog på servern, oavsett vilket fildelningsprotokoll som används.

## Teknisk miljö

| Programvara | Version |
|---|---|
| Värdsystem | macOS, Apple Silicon |
| VirtualBox | 7.2.22 |
| Oracle Linux | 10 |
| Vagrant | 2.4.9 |
| Ansible | 15.1.0 |
| Ansible Core | 2.22.1 |
| ansible.posix | 2.2.2 |
| community.general | 14.1.0 |
| Samba | 4.24.5 |
| NFS | 4.2 |

Git och GitHub användes för versionshantering och dokumentation.

## Highlights

### Manuell infrastruktur

Tre virtuella maskiner skapades och konfigurerades manuellt. Nätverkskommunikation, NFS, gruppbehörigheter och beständiga monteringar konfigurerades och verifierades.

![Virtuella maskiner](pics/u1_vms.png)

### Automatiserad konfiguration

Med Vagrant och Ansible automatiserades skapandet och konfigurationen av infrastrukturen.

![Ansible Playbook](pics/ansible_playbook_check.png)

### Fildelning mellan Linux och macOS

Genom Samba kunde även macOS ansluta till den befintliga NFS-serverns gemensamma katalog.

![CorpIT i Finder](pics/smb_mac.png)

Filer skapade från macOS kunde läsas från båda Linuxklienterna, och filer skapade från Linux blev tillgängliga i Finder.

### Idempotens

Genom upprepade körningar av Ansible verifierades att en redan korrekt konfigurerad miljö inte förändrades.

![Idempotenstest](pics/idempotens.png)

### Reproducerbarhet

Samtliga tre Vagrant-maskiner och deras virtuella diskar raderades. Infrastrukturen återskapades därefter från grunden med Vagrant och Ansible.

Ingen manuell konfiguration behövde utföras i de virtuella maskinerna.

Efter återskapningen verifierades fildelning, filbehörigheter, SELinux, idempotens och beständighet efter omstart.

## Återskapa infrastrukturen

Förutsättningar är VirtualBox, Vagrant och Ansible på en värdmaskin med Apple Silicon.

Installera projektets Ansible-beroenden:

```bash
ansible-galaxy collection install -r requirements.yml
```

Skapa och konfigurera infrastrukturen:

```bash
vagrant up
ansible-playbook -i inventory.ini nfs.yml
ansible-playbook -i inventory.ini samba.yml
```

Vid den första körningen av Samba-playbooken efterfrågas ett lösenord för Sambaanvändaren.

Från macOS kan den gemensamma katalogen därefter nås via Finder:

```
smb://192.168.56.20/CorpIT
```

## Uppgifter och dokumentation

| Uppgift | Dokumentation |
|---|---|
| Uppgift 1 – Manuell NFS-konfiguration | [uppgift1.md](uppgift1.md) |
| Uppgift 2 – Vagrant | [uppgift2.md](uppgift2.md) |
| Uppgift 3 – Ansible | [uppgift3.md](uppgift3.md) |
| Uppgift 4 – Samba | [uppgift4.md](uppgift4.md) |

## Konfigurationsfiler

| Fil | Funktion |
|---|---|
| [Vagrantfile](Vagrantfile) | Definition av infrastrukturen |
| [inventory.ini](inventory.ini) | Maskiner och gemensamma variabler |
| [nfs.yml](nfs.yml) | Automatiserad NFS-konfiguration |
| [samba.yml](samba.yml) | Automatiserad Samba-konfiguration |
| [smb.conf.j2](templates/smb.conf.j2) | Jinja2-mall för Samba |
| [requirements.yml](requirements.yml) | Ansible-beroenden |

## Reflektioner och avgränsningar

Projektet är avsett för en lokal laborationsmiljö och inte för produktionsdrift.

Tekniska lärdomar, problem, lösningar och säkerhetsmässiga avgränsningar dokumenteras i [reflektioner.md](reflektioner.md).

Projektets arbetsmoment dokumenteras i [Projektstatus.md](Projektstatus.md).

## Användning av LLM

ChatGPT användes löpande som virtuellt studiestöd, bollplank och hjälp vid felsökning, dokumentation och förståelse av tekniska begrepp.

ChatGPT bistod även med kod- och konfigurationsförslag. I uppgift 4 användes ChatGPT mer omfattande, i enlighet med uppgiftsinstruktionerna, eftersom Samba inte behandlats under kursen.

ChatGPT användes via chatt och inte som agent.

När arbetet i stort sett var färdigt användes Claude Code för att granska det ur en ny synvinkel. Claude användes som agent, med tillgång till projektmappen, och dess insats var begränsad:

- Läste dokumentation, kod och presentation och jämförde dem med uppgiftsinstruktionerna och lärarens kod.
- Kontrollerade maskinernas tillstånd och körde mina playbooks i check mode, utan att ändra konfigurationen.
- Gav förbättringsförslag, till exempel om en trasig bildlänk som jag själv rättade.
- Skrev på min begäran två kortare stycken i uppgift 3 (källhänvisningen till lärarens playbook och förklaringen av `ansible_python_interpreter`) samt denna beskrivning.

Claude skrev ingen kod eller konfiguration i projektet.

Jag genomförde själv arbetet i terminalen, redigerade konfigurationsfilerna, genomförde testerna och hanterade versionshanteringen.

## Video

- [Videopresentation](https://youtu.be/-JWLwEM6Akk)
- Bonus: [Se Vagrant förstöras och sedan återskapas med Ansible...](https://youtu.be/kQVwRyNNojw)

