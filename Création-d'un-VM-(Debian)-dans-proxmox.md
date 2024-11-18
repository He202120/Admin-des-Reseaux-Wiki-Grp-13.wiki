# Manuel d'installation d'une VM Debian dans Proxmox

## Étape 1 : Création de la VM  
Dans le menu de Proxmox, cliquez sur le bouton en haut à droite "Create VM".

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/426bf532-2171-4c42-b257-6410d7bf8e85)
</details>

## Étape 2 : Paramétrage de la VM  
Une fois dans le menu de paramétrage de la VM, configurez les options en fonction des besoins. Pour simplifier, chaque paramètre est divisé en sections.

### General  
Dans ce menu, vous devez choisir un nom et un identifiant pour votre VM.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/89b47b8c-ad0a-4045-8c26-91e66f8a4973)
</details>

### OS  
Ce menu permet de sélectionner l'OS pour la VM. Dans notre cas, choisissez l'ISO Debian téléchargé précédemment. Pour plus de détails sur le paramétrage de l'ISO, consultez [le lien suivant](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Cr%C3%A9ation-et-param%C3%A8trage-d'un-ISO-(debian)).

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/13a440ba-552d-4b40-a49d-fa07eabd9d70)
</details>

### System  
Dans cette interface, sélectionnez le type de terminal souhaité. Pour notre TP, choisissez **SPICE**.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/5da4e265-b128-49d1-8227-1091e9c802d6)
</details>

### Disks  
Dans ce menu, ajustez la taille de votre disque VM pour ne pas dépasser les 32GB d'espace total, en tenant compte de l'espace requis pour toutes les VMs.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/03c46f79-6cdb-449f-8645-2eaf0d8e9934)
</details>

### CPU  
Ajustez le nombre de cœurs à 2 pour un traitement plus rapide, et définissez le type de CPU sur **host** pour utiliser directement les caractéristiques du processeur physique de l'hôte.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/af0f6f98-60a7-466e-a14a-75cf151ea58f)
</details>

### Memory  
Ce paramètre peut rester par défaut, mais il peut être ajusté si vous avez besoin de plus de mémoire.

### Network  
Sélectionnez le bridge à connecter à votre VM. Veuillez suivre ces consignes pour chaque VM :
1. La première VM doit être connectée au réseau **vmbr1**
2. La seconde VM au réseau **vmbr2**
3. La troisième VM aux réseaux **vmbr1** et **vmbr2**

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/88f4dc86-74f3-409c-af95-5a127cf5543f)
</details>

### Confirm  
Vérifiez les paramètres que vous avez renseignés, puis confirmez la création de la VM.

## Lancement de la VM et paramétrage de Debian  
Une fois la VM installée, sélectionnez-la, puis rendez-vous dans l'interface **Console**.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/06ef0236-cf75-4e6e-a862-2ac989246b75)
</details>

Pour configurer Debian, suivez les instructions dans cette vidéo :  
[Configurer Debian pour la première fois](https://www.youtube.com/watch?v=XEoO1FgIel4)
