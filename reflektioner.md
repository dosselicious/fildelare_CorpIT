# Reflektioner

2026-12-14 – Inventering och virtualisering

## Resurshantering

Vid inventeringen av min befintliga miljö upptäckte jag att tidigare laborationer hade lämnat efter sig virtuella maskiner som inte längre användes. Genom att identifiera och avveckla dessa frigjorde jag lagringsutrymme.

Jag anpassade även de nya maskinernas tilldelning av minne och CPU efter deras planerade användningsområden.

## Effektivisering genom kloning

I stället för att klona originalmaskinen tre gånger och därefter konfigurera varje maskin individuellt valde jag att klona successivt anpassade maskiner.

Jag skapade först servern, klonade denna till den första klienten, anpassade klientens resurser och klonade sedan klienten för att skapa den andra klienten.

På så sätt minskade jag antalet manuella konfigurationsmoment. Principen kan även användas i större miljöer genom att arbeta med förkonfigurerade grundmaskiner, så kallade Golden Images.

*En potentiell nackdel med att klona befintliga maskiner är att man inte bara ärver önskvärda inställningar, utan även eventuella defekter, säkerhetsbrister och gamla konfigurationer. Ett fel i grundmaskinen riskerar därmed att fortplantas till samtliga kloner.*

### SSH och kloning

Vid kloningen återanvändes befintlig SSH-konfiguration, vilket förenklade administrationen av maskinerna.

I en produktionsmiljö bör klonernas systemidentiteter och SSH-värdnycklar säkerställas som unika. I denna isolerade laborationsmiljö valde jag att avgränsa arbetet till den efterfrågade funktionaliteten.

## Automatisering och verifiering

Genom att använda en for-loop kunde jag kontrollera samtliga virtuella maskiners konfiguration med ett enda kodblock. Det gjorde verifieringen mer enhetlig och minskade behovet av repetitiva kommandon.

## Verifiering av konfigurationsfiler

På klient 2 upptäckte jag ett syntaxfel i `/etc/fstab`,
trots att NFS-monteringen fungerade.

Det visar vikten av att verifiera både funktionalitet
och underliggande konfiguration.

## Behörigheter vid filflytt

Jag upptäckte att filer som skapades direkt i den delade
katalogen ärvde gruppägarskap och behörigheter, medan
flyttade filer behöll sina ursprungliga inställningar.

Setgid och default ACL garanterar alltså inte enhetliga
behörigheter vid filflytt. Detta behöver beaktas i en
verklig företagsmiljö.

## Verifiering efter omstart

Genom att starta om samtliga maskiner kunde jag
verifiera att tjänster, nätverkskonfiguration och
NFS-monteringar fungerade utan manuella ingrepp.

En fungerande konfiguration bör även vara beständig.

## Idempotens

En viktig skillnad mellan traditionella shellskript och
Ansibles tillståndsbaserade moduler är att Ansible kan
kontrollera om det önskade tillståndet redan är uppfyllt.

Det gör det möjligt att köra samma playbook upprepade
gånger utan onödiga konfigurationsändringar.

## Check mode

Med --check kan jag undersöka vilka förändringar en
playbook avser att genomföra innan den exekveras.

Det är särskilt värdefullt vid administration av ett
stort antal servrar.

## SSH och säkerhet

I labbmiljön valde jag att följa lärarens lösning och
avaktivera strikt verifiering av SSH-värdnycklar.

I en produktionsmiljö skulle jag istället verifiera
och registrera respektive servers värdnyckel.

## Villkorsstyrd exekvering

Genom register och when kan Ansible anpassa exekveringen
efter målmaskinens befintliga tillstånd.

Kontrollen av firewalld visade också varför failed_when
är användbart. En returkod som inte är 0 behöver inte
innebära att något har gått fel i konfigurationsprocessen.

## Verifiering och anpassning av playbook

Trots att Ansible rapporterade en lyckad montering
upptäcktes en varning vid verifieringen av fstab.

Genom att komplettera playbooken med register, when
och daemon_reload kan omläsning av systemd utföras
automatiskt när monteringsmomentet förändrar systemet.

Detta visar värdet av att verifiera systemets faktiska
tillstånd även när Ansible rapporterar en lyckad körning.

### SELinux och regressionstestning

SELinux utgör ett ytterligare säkerhetslager utöver
traditionella Linuxbehörigheter och ACL.

Genom att använda en katalogspecifik säkerhetskontext
kunde vi undvika att ge Samba generella undantag
från säkerhetspolicyn.

Regressionstestning genomfördes efter förändringen
för att säkerställa att befintlig NFS-funktionalitet
inte påverkades negativt.

## Infrastructure as Code och reproducerbarhet

Genom att radera samtliga automatiskt konfigurerade virtuella maskiner och återskapa dem med Vagrant och Ansible kunde jag verifiera att lösningen inte var beroende av tidigare manuella konfigurationer.

Detta illustrerar en av de stora fördelarna med Infrastructure as Code. Konfigurationsfilerna beskriver inte bara infrastrukturen utan kan också användas för att återskapa den.

En fungerande miljö är inte nödvändigtvis en reproducerbar miljö. Genom att testa återskapning från grunden kunde jag verifiera båda egenskaperna.

Idempotenstest och återanslutning via MacOs gick bra.

## Övrigt
Jag tycker att arbetet, med AI som studiestöd och bollplank, gick smidigt.
Det känns spontant som att jag haft en fördel som arbetar i macOS, eftersom det smidigt samarbetar med Linux.
Terminalen och SSH fungerar på liknande sätt, och Ansible kunde köras direkt på datorn. 
På Windows hade jag behövt gå via WSL.
