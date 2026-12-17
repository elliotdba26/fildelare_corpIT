# Fildelare - CorpIT

CorpIT lämnar Microsoft 365 och behöver ett internt alternativ till OneDrive.
Det här repot innehåller en komplett, reproducerbar fildelningsmiljö:

- en **NFS-server** och **två Linuxklienter** som delar en mapp
- allt skapas med **Vagrant** och konfigureras med **Ansible**
- samma mapp delas också till **Windows** via **Samba**

## Uppgifter

| Uppgift | Fil | Innehåll |
| ------- | --- | -------- |
| 1 | [uppgift1.md](uppgift1.md) | NFS manuellt i VirtualBox |
| 2 | [uppgift2.md](uppgift2.md) | 3 VM med Vagrant |
| 3 | [uppgift3.md](uppgift3.md) | Ansible från WSL (Bonus) |
| 4 | [uppgift4.md](uppgift4.md) | Samba till Windows (Bonus) |

## Highlights

### Vagrant startar tre maskiner
![vagrant status](images/vagrant-status.png)

### Ansible konfigurerar server och klienter
![ansible](images/ansible.png)

### Filerna syns på alla tre maskiner
![nfs](images/nfs-test.png)

### Windows når samma mapp via Samba
![samba](images/samba-windows.png)
