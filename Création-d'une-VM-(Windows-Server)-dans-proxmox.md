# Contexte
 procédure à suivre pour créer une machine virtuelle (Windows Server) dans **Proxmox**.

---

# Procédure

## Général
1. Accédez à l'onglet **"Virtual Machine"**.
2. Cliquez sur le bouton **"Create VM"**.
3. Sélectionnez le **node** où créer la machine virtuelle, puis configurez :  

![image](https://github.com/user-attachments/assets/35f28314-2130-423e-b7bf-325ab7bdf0fd) 

---

## OS
- Choisissez l'**image ISO** à utiliser pour créer la machine virtuelle.   

![image](https://github.com/user-attachments/assets/0478553f-1828-4619-b35d-3acd413a7ddf)  


![image](https://github.com/user-attachments/assets/8a4e9af1-fe1a-4005-b3e6-679c242ba57d) 


---

## Système
- Conservez les **paramètres par défaut**.    

![image](https://github.com/user-attachments/assets/843400b8-073b-483f-b1b4-2d3b42fa6e88)   
---

## Disques
- Modifiez la taille du disque à **50 GiB maximum**.
- Conservez les **autres paramètres par défaut**.   

![image](https://github.com/user-attachments/assets/4ff2acbd-b1b5-4b18-82fc-b1f5ea261c5f)   


---

## CPU
- Conservez les **paramètres par défaut**.    

![image](https://github.com/user-attachments/assets/62eed4fb-5fc9-4e7c-8133-01c5c43f7b8d)  


---

## Mémoire
- Conservez les **paramètres par défaut**.  

  
![image](https://github.com/user-attachments/assets/a4d4979a-573d-463b-8894-e09f9b324d38)  


---

## Réseau
- Sélectionnez le **Bridge** auquel connecter la machine virtuelle.  

![image](https://github.com/user-attachments/assets/dadb0cdf-6d46-4502-af31-6621a6537da5)   


---

## Finalisation
1. Vérifiez les paramètres dans le tableau récapitulatif.
2. Si tout est correct, cliquez sur **"Finish"** pour finaliser la création de la machine virtuelle.
