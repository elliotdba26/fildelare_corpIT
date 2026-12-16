# Fildelare - CorpIT

CorpIT lämnar Microsoft 365 och behöver ett internt alternativ till OneDrive.
Det här repot innehåller en komplett, reproducerbar fildelningsmiljö:

- en **NFS-server** och **två Linuxklienter** som delar en mapp
- allt skapas med **Vagrant** och konfigureras med **Ansible**
- samma mapp delas också till **Windows** via **Samba**
