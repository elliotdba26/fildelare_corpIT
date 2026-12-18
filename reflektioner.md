#### 1. Ansible funkar inte på Windows, så får använda WSL
#### 2. WSL krånglade när jag laddade ner med en distro från början.
#### 3. Använder Debian i WSL istället för Linux Oracle för det drar mindre resurser och är lika stabilt.
#### 4. Gruppen `nfsshare` måste ha samma GID (2000) på alla maskiner, NFS jämför siffror och inte namn.
#### 5. Vagrants SSH-nycklar ligger på Windows-disken och får för öppna rättigheter i WSL, så de måste kopieras till `~/.ssh` och få `chmod 600`.
#### 6. Samba gav "Access Denied" för att `vagrant` inte var med i `nfsshare`. Playbooken hade inte körts på de nya VM:arna.
#### 7. Windows såg inte filer från klienterna förrän jag skapade något från Windows. Löstes med `oplocks = no`, eftersom mappen delas med både NFS och Samba.
#### 8. VirtualBox gav "Access denied" när jag flyttade VM:arna till en annan disk, det var rättigheterna på mappen.
#### 9. Efter inspelningen märkte jag att några slides hade stavfel och inte var uppdaterade, t.ex. "Fyra risker" fast tabellen bara hade tre rader.
