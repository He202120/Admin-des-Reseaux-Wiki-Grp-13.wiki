# Création d'un cluster de deux nœuds proxmox
## Etape 1
Pour commencer, on va se diriger sur l'interface proxmox via ce lien ([ici](https://hyp-01.lssystem.be/#v1:0:=qemu%2F4131:4:::::8::)). Une fois connecté sur l'interface dirigé vous sur la nouvelle machine qui vous a été ajoutée (cela doit être:`hyp-stu-GID2`). Maintenant, il vous faut installer un proxmox comme durant le tp1 (voici le lien vers cette étape: [ici](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Premier-TP#%C3%A9tape-1))

## Etape 2
UnE fois dessus cliqué sur l'interface console, par la suite vous devez supprimer le contenu du dossier `/etc/apt/sources.list.d/*` à l'aide de la commande `rm /etc/apt/sources.list.d/*`. Dirigez-vous ensuite vers le fichier `/etc/apt/sources.list` et éditez-le avec la commande `nano  /etc/apt/sources.list`. Une fois dedans, il vous faut modifier le fichier par ce ceci:  
```
deb http://ftp.debian.org/debian bookworm main contrib  
deb http://ftp.debian.org/debian bookworm-updates main contrib  
  
# Proxmox VE pve-no-subscription repository provided by proxmox.com,  
# NOT recommended for production use  
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription  
  
# security updates  
deb http://security.debian.org/debian-security bookworm-security main contrib
```
  
**Vous pouvez maintenant répeter cela pour l'autre machine hyperviseur**.

## Etape 3
