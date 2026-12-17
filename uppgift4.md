# Uppgift 4 - Samba (Bonus)

Kör uppgift 3 först, så att mappen och gruppen `nfsshare` finns.

| VM           | Roll           | IP            |
| ------------ | -------------- | ------------- |
| `nfs-server` | NFS + Samba    | 192.168.56.10 |
| Windows-host | Samba-klient   | 192.168.56.1  |

Delad mapp på servern: `/srv/nfs/shared`. Nås från Windows som `\\192.168.56.10\corpit`.

## 1. Logga in på servern (Git Bash)

```bash
vagrant ssh nfs-server
```

## 2. Installera Samba

```bash
sudo dnf install -y samba samba-common-tools
sudo systemctl enable --now smb
```

## 3. Dela mappen

```bash
sudo vim /etc/samba/smb.conf
# Lägg till detta på slutet av filen.
[corpit]
   path = /srv/nfs/shared
   read only = no
   valid users = @nfsshare
   force group = nfsshare
   create mask = 0660
   directory mask = 2770
   oplocks = no
   level2 oplocks = no
# Sen.
testparm -s
sudo systemctl restart smb
```

## 4. SELinux och brandvägg

SELinux stoppar annars Samba från att skriva i mappen:

```bash
sudo setsebool -P samba_export_all_rw on
```

Öppna brandväggen för Samba (bara om firewalld körs):

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
```

## 5. Samba-lösenord

Samba har egna lösenord. Sätt ett för `vagrant` (som redan är med i `nfsshare`):

```bash
sudo smbpasswd -a vagrant
```

## 6. Anslut från Windows

1. Utforskaren > **Den här datorn** > **Anslut nätverksenhet**
2. Mapp: `\\192.168.56.10\corpit`
3. Bocka i **Anslut med andra autentiseringsuppgifter**
4. Användare: `nfs-server\vagrant`, lösenord från steg 5

## 7. Testa (Git Bash)

Skapa `from-windows.txt` i nätverksenheten i Windows. Sen:

```bash
vagrant ssh nfs-client1 -c "ls -l /mnt/nfs_shared"
vagrant ssh nfs-client2 -c "touch /mnt/nfs_shared/from-client2-to-windows.txt"
# Tryck F5 i Utforskaren så syns filen i Windows.
```

`from-windows.txt` ska synas på klienten, och `from-client2-to-windows.txt` ska synas i Windows.
