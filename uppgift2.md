# Uppgift 2 - Vagrant

| VM            | Roll   | IP            |
| ------------- | ------ | ------------- |
| `nfs-server`  | server | 192.168.56.10 |
| `nfs-client1` | klient | 192.168.56.11 |
| `nfs-client2` | klient | 192.168.56.12 |

## 1. Vagrantfile
Kopiera `Vagrantfile` från repot
```bash
curl -O https://raw.githubusercontent.com/elliotdba26/fildelare_corpIT/main/Vagrantfile
```

## 2. Starta maskinerna

```bash
cd fildelare_corpIT
vagrant up
vagrant status
```

`vagrant status` ska visa tre maskiner som `running`.

## 3. Testa att de når varandra

```bash
vagrant ssh nfs-client1 -c "ping -c 2 192.168.56.10"
vagrant ssh nfs-client2 -c "ping -c 2 192.168.56.10"
```

## Användbara kommandon

```bash
vagrant ssh nfs-server   # logga in på en maskin
vagrant halt             # stäng av alla
vagrant destroy -f       # ta bort alla
```
