# Manuel d'installation d'une VM Debian dans Proxmox
## Etape 1 : Création de la VM
Dans le menu de proxmox, cliqué sur le bouton en haut à droit "Create VM"
![image](https://github.com/user-attachments/assets/426bf532-2171-4c42-b257-6410d7bf8e85)
## Etape 2 : Paramètrage de la VM
Une fois dans le menu de paramètrage de la VM il vous faudra choisir des paramètre en fonction de nos besoins. Pour vous faciliter la vie je vais diviser chaque paramètre en partie 
### General
Dans ce menu vous aller devoir choisir un nom et un id pour votre vm.
![image](https://github.com/user-attachments/assets/89b47b8c-ad0a-4045-8c26-91e66f8a4973)
### OS
Ce menu sert a choisir l'OS sur laquel nous voulons que notre vm tourne, dans notre cas nous voulons utiliser notre ISO debian que nous avons téléchargé dans l'étape d'avant pour plus de détails rendez vous ici : [paramètrage d'un ISO (debian)](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Cr%C3%A9ation-et-param%C3%A8trage-d'un-ISO-(debian))
![image](https://github.com/user-attachments/assets/13a440ba-552d-4b40-a49d-fa07eabd9d70)
### System
Dans cette interface nous pouvons choisir le type de terminal que nous voulons, pour notre tp nous allons choisir SPICE.
![image](https://github.com/user-attachments/assets/5da4e265-b128-49d1-8227-1091e9c802d6)
### Disks
Nous allons devoir dans ce menu changer la taille de notre disque VM car la taille total ne peut pas dépasser les 32 donc si on additionne la taille total de toute les VMs elle ne peut pas dépasser nos 32Gb d'origine.
![image](https://github.com/user-attachments/assets/03c46f79-6cdb-449f-8645-2eaf0d8e9934)
### CPU
Nous allons ici changer le nombre de coeurs à 2 pour avoir un traitement un peu plus rapide et nous allons changer le type en host pour utiliser directement les caractéristiques du processeur physique de l'hôte.
![image](https://github.com/user-attachments/assets/af0f6f98-60a7-466e-a14a-75cf151ea58f)
### Memory
Ce paramètre peut rester par default mais vous pouvez le changer si vous avez besoin de plus de mémoire
### Network
Vous allez devoir chosir le bridge que vous voulez connecter à votre vm. Veuillez respecter les consignes qui suivent pour chaque VM.
1. La première VM doit être connectée au réseau vmbr1 
2. La seconde VM au réseau vmbr2 
3. La troisième VM au réseau vmbr1 et vmbr2 
![image](https://github.com/user-attachments/assets/88f4dc86-74f3-409c-af95-5a127cf5543f)
### Confirm 
Vous pouvez maintenant visualiser les différents paramètres que vous avez renseigné et vous pouvez alors confirmer.
## Lancement de la VM et paramètrage du debian
Un fois la VM installé vous pouvez cliquer dessus et vous rendre dans l'interface console 
![image](https://github.com/user-attachments/assets/06ef0236-cf75-4e6e-a862-2ac989246b75)
Pour ce qui est des différentes question de configuration du debian je vous ramène a cette vidéo qui explique comment le configurer correctement.
https://www.youtube.com/watch?v=XEoO1FgIel4

