# Uppgift 1 - NFS-server och Linuxklienter

**Upplägg**

| VM            | Roll   | IP (host-only) |
| ------------- | ------ | -------------- |
| `nfs-server`  | server | 192.168.56.10  |
| `nfs-client1` | klient | 192.168.56.11  |
| `nfs-client2` | klient | 192.168.56.12  |

Delad mapp på servern: `/srv/nfs/shared`. Monteras på klienterna i `/mnt/corpit`.

## 1. Skapa VM:arna i VirtualBox

Installera en Linux-VM, stäng av den och klona den tre gånger från Git Bash
```bash
VBoxManage clonevm "<vm>" --name "corpit-nfs-server"  --register
VBoxManage clonevm "<vm>" --name "corpit-nfs-client1" --register
VBoxManage clonevm "<vm>" --name "corpit-nfs-client2" --register
```
Servern och klienterna behöver inte vara kraftfulla, så minska resurserna och
kör dem i headless:

```bash
for vm in corpit-nfs-server corpit-nfs-client1 corpit-nfs-client2; do
  VBoxManage modifyvm "<vm>" --memory 1024 --cpus 1 --vram 16
  VBoxManage modifyvm "<vm>" --graphicscontroller vmsvga --accelerate3d off
  VBoxManage startvm  "<vm>" --type headless
done
```
Ge varje VM ett host-only-nätkort (VirtualBox > Nätverk > Adapter 2 > *Host-only*) så att de når varandra och hostmaskinen.

## 2. Servern

```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server

sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```

```bash
sudo vim /etc/exports
# add this to the exports file 
/srv/nfs/share <clients_ip>/24(rw,sync,no_subtree_check)
```
Öppna brandväggen för NFS:

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
```
## 3. Klienterna
```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs <server_ip>:/srv/nfs/share /mnt/nfs/share
df -h /mnt/nfs/share
```

```bash
# på servern
touch /srv/nfs/share/test-server.txt
# på klient 1
touch /mnt/nfs/share/test-klient1.txt
# på klient 2
touch /mnt/nfs/share/test-klient2.txt
```
### Kör `ls -l` i den delade mappen på alla tre. Alla tre ska synas.
