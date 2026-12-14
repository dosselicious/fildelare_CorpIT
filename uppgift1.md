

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

## 5. Konfiguration av NFS-server

## 6. Konfiguration av NFS-klienter

## 7. Verifiering av fildelning