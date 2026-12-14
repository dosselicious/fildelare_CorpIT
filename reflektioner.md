Reflektioner

2026-12-14 – Inventering och virtualisering

Resurshantering

Vid inventeringen av min befintliga miljö upptäckte jag att tidigare laborationer hade lämnat efter sig virtuella maskiner som inte längre användes. Genom att identifiera och avveckla dessa frigjorde jag lagringsutrymme.

Jag anpassade även de nya maskinernas tilldelning av minne och CPU efter deras planerade användningsområden.

Effektivisering genom kloning

I stället för att klona originalmaskinen tre gånger och därefter konfigurera varje maskin individuellt valde jag att klona successivt anpassade maskiner.

Jag skapade först servern, klonade denna till den första klienten, anpassade klientens resurser och klonade sedan klienten för att skapa den andra klienten.

På så sätt minskade jag antalet manuella konfigurationsmoment. Principen kan även användas i större miljöer genom att arbeta med förkonfigurerade grundmaskiner, så kallade Golden Images.

*En potentiell nackdel med att klona befintliga maskiner är att man inte bara ärver önskvärda inställningar, utan även eventuella defekter, säkerhetsbrister och gamla konfigurationer. Ett fel i grundmaskinen riskerar därmed att fortplantas till samtliga kloner.*

Automatisering och verifiering

Genom att använda en for-loop kunde jag kontrollera samtliga virtuella maskiners konfiguration med ett enda kodblock. Det gjorde verifieringen mer enhetlig och minskade behovet av repetitiva kommandon.

