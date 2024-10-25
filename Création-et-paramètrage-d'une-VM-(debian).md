# Manuel d'installation d'une VM Debian dans Proxmox

Ce guide explique comment installer une machine virtuelle (VM) Debian sur Proxmox en téléchargeant une image ISO depuis un lien.

---

## Étape 1 : Accéder à la section locale de l'hyperviseur

Tout d'abord, connectez-vous à l'interface web de votre hyperviseur Proxmox et rendez-vous dans la section **local** de l'hyperviseur où vous souhaitez ajouter l'ISO.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>

  ![image](https://github.com/user-attachments/assets/f1b33fb3-c4dc-43b5-a99a-2cb4e6f5efde)
  
</details>

---

## Étape 2 : Accéder à l'interface des images ISO

Dans la section locale, cliquez sur l'onglet **ISO Images**. Cet onglet vous permet de gérer les fichiers ISO disponibles pour créer des machines virtuelles.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>

  ![image](https://github.com/user-attachments/assets/8e552c99-f3a3-4be6-8938-d19d8d3943ff)
  
</details>

---

## Étape 3 : Télécharger une image ISO

Proxmox vous offre deux options pour ajouter une image ISO :
1. **Téléverser un fichier ISO** : si vous avez déjà téléchargé une ISO localement sur votre machine.
2. **Télécharger une ISO via un lien** : Proxmox téléchargera l'ISO à partir d'une URL.

Nous allons choisir la deuxième option pour télécharger une ISO Debian directement depuis le web.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>

  ![image](https://github.com/user-attachments/assets/ccf71750-3e7d-4751-92aa-186b367d98cc)
  
</details>

---

## Étape 4 : Télécharger l'ISO Debian via une URL

1. Dans l'interface des images ISO, cliquez sur **URL** pour ajouter un lien vers une ISO.
2. Appuyez sur **Query URL** pour entrer l'URL de l'image ISO Debian.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>

  ![image](https://github.com/user-attachments/assets/f058433f-146a-43a6-b566-85a773b3867c)
  
</details>

---

## Étape 5 : Lancer le téléchargement

Une fois que l'URL de l'ISO Debian a été vérifiée, un bouton **Download** apparaîtra. Cliquez dessus pour lancer le téléchargement de l'ISO directement dans Proxmox.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>

  ![image](https://github.com/user-attachments/assets/6350f403-9c14-49c4-9129-9d1462cdec56)
  
</details>
