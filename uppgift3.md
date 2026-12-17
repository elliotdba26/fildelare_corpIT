# Uppgift 3 - Ansible (Bonus)

Ansible kan inte styra andra maskiner från Windows, så vi kör det i WSL (Debian).

| Fil             | Innehåll                                     |
| --------------- | -------------------------------------------- |
| `inventory.ini` | Maskinerna (`nfs_server`, `nfs_client`) och variabler |
| `nfs.yml`       | Playbooken: en play för servern, en för klienterna |

Delad mapp på servern: `/srv/nfs/shared`. Monteras på klienterna i `/mnt/nfs_shared`.

## 1. Installera WSL och Debian

I CMD eller PowerShell (som administratör):

```powershell
wsl --install --no-distribution
```

Starta om Windows och installera Debian:

```powershell
wsl --install -d Debian
```

Välj användarnamn och lösenord. Debian öppnas senare med `wsl -d Debian`.

## 2. Installera Ansible (i Debian)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ansible
ansible --version
```

## 3. Starta maskinerna (Git Bash)

```bash
vagrant up
```

## 4. Kopiera SSH-nycklarna (i Debian)

Gå till repot i Git Bash och starta Debian därifrån:

```bash
cd ~/Documents/github/fildelare_corpIT # Eller vart den sparades.
wsl -d Debian
```

Vagrants nycklar ligger på Windows-disken. Kopiera dem till `~/.ssh` och lås dem:

```bash
mkdir -p ~/.ssh

cp .vagrant/machines/nfs-server/virtualbox/private_key ~/.ssh/nfs-server_key
cp .vagrant/machines/nfs-client1/virtualbox/private_key ~/.ssh/nfs-client1_key
cp .vagrant/machines/nfs-client2/virtualbox/private_key ~/.ssh/nfs-client2_key

chmod 600 ~/.ssh/nfs-server_key ~/.ssh/nfs-client1_key ~/.ssh/nfs-client2_key
```

Testa att Ansible når alla tre:

```bash
ansible all -i inventory.ini -m ping
```

## 5. Kör playbooken

```bash
ansible-playbook -i inventory.ini nfs.yml
```

## 6. Testa (Git Bash)

```bash
vagrant ssh nfs-server  -c "touch /srv/nfs/shared/from-server.txt"
vagrant ssh nfs-client1 -c "touch /mnt/nfs_shared/from-client1.txt"
vagrant ssh nfs-client2 -c "touch /mnt/nfs_shared/from-client2.txt"

vagrant ssh nfs-server  -c "ls -l /srv/nfs/shared"
vagrant ssh nfs-client1 -c "ls -l /mnt/nfs_shared"
vagrant ssh nfs-client2 -c "ls -l /mnt/nfs_shared"
```

Alla tre filerna ska synas på alla tre maskiner.

## Stäng av WSL

När du är klar, stäng av WSL så att `vmmem` använder inte resurser (Git Bash eller CMD):

```bash
wsl --shutdown
```
