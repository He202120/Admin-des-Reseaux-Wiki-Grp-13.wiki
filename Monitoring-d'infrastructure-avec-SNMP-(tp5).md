# Déploiement simplifié de LibreNMS pour surveiller Proxmox

Réalisé par Zanmo Wilfried et Charlier Martin

## 1. Introduction
Ce guide explique comment installer LibreNMS directement sur une machine virtuelle Linux (Ubuntu) hébergée sur Proxmox. La configuration est simplifiée pour éviter des éléments complexes comme Docker ou des bases de données volumineuses tout en assurant la surveillance efficace des hôtes Proxmox via SNMP.

---

## 2. Installation de LibreNMS sur Ubuntu

### 2.1. Prérequis
Assurez-vous d'avoir :
- Une VM avec Ubuntu 22.04 ou plus récent.
- Un utilisateur avec des privilèges sudo.
- Accès à Internet pour installer les paquets requis.

### 2.2. Étapes d'installation

#### 2.2.1 Mettre à jour le système
Commencez par mettre à jour votre système :
```bash
sudo apt update && sudo apt upgrade -y
```

#### 2.2.2 Installer les dépendances essentielles
Installez les paquets nécessaires pour LibreNMS :
```bash
sudo apt install curl wget unzip snmp snmpd git rrdtool python3-pip fping php-cli php-snmp php-curl php-mbstring php-xml php-zip php-gd -y
```

#### 2.2.3 Télécharger et configurer LibreNMS
1. Téléchargez LibreNMS :
```bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
sudo chown -R www-data:www-data librenms
sudo chmod -R 775 librenms
```

2. Configurez le chemin PHP :
Ajoutez `/opt/librenms` au fichier `php.ini` pour permettre l’exécution des scripts PHP :
```bash
sudo nano /etc/php/7.4/cli/php.ini
```
Ajoutez cette ligne à la fin :
```ini
include_path = ".:/opt/librenms"
```
Redémarrez PHP si nécessaire :
```bash
sudo systemctl restart php7.4-fpm
```

#### 2.2.4 Configurer le service SNMP local (facultatif)
1. Configurez SNMP sur la VM :
```bash
sudo nano /etc/snmp/snmpd.conf
```
2. Utilisez cette configuration minimale :
```conf
agentAddress udp:161
rocommunity public
sysLocation "LibreNMS VM"
sysContact admin@domain.tld
```
3. Redémarrez le service SNMP :
```bash
sudo systemctl restart snmpd
```

#### 2.2.5 Configurer un serveur web léger (lighttpd)
Pour simplifier, nous utiliserons lighttpd comme serveur web au lieu de Nginx ou Apache :
```bash
sudo apt install lighttpd -y
sudo lighttpd-enable-mod fastcgi-php
sudo service lighttpd restart
```
Configurez le document root pour LibreNMS :
```bash
sudo nano /etc/lighttpd/lighttpd.conf
```
Ajoutez cette ligne dans la section de configuration :
```conf
server.document-root = "/opt/librenms/html"
```
Redémarrez lighttpd :
```bash
sudo systemctl restart lighttpd
```

Accédez ensuite à l’interface web via l’adresse IP de la VM dans votre navigateur (exemple : http://192.168.x.x).

---

## 3. Configuration SNMP sur les serveurs Proxmox

### 3.1. Activer SNMP sur Proxmox
1. Connectez-vous à chaque hôte Proxmox via SSH.
2. Installez SNMP :
```bash
sudo apt update && sudo apt install snmpd -y
```

3. Configurez le fichier SNMP :
```bash
sudo nano /etc/snmp/snmpd.conf
```
Ajoutez ou modifiez les lignes suivantes :
```conf
agentAddress udp:161
rocommunity public
sysLocation "Proxmox Server"
sysContact admin@domain.tld
```

4. Redémarrez le service SNMP :
```bash
sudo systemctl restart snmpd
```

### 3.2. Ajouter les serveurs Proxmox à LibreNMS
1. Accédez à l’interface web de LibreNMS sur la VM.
2. Allez dans **Settings > Add Device**.
3. Entrez l’adresse IP de l’hôte Proxmox, la communauté SNMP (par défaut : `public`), et ajoutez-le.

---

## 4. Concepts liés à SNMP

### 4.1. OID et MIB
- **OID (Object Identifiers)** : Représentent des objets spécifiques dans un système surveillé (CPU, RAM, etc.).
- **MIB (Management Information Base)** : Définit les OID et organise leur structure.

### 4.2. Authentification et Community
- **Community strings** : Simples "mots de passe" pour SNMP v1/v2c (par exemple, `public`).
- **SNMPv3** : Introduit une authentification sécurisée et le chiffrement.

### 4.3. SNMP Traps
- Notifications automatiques envoyées par un périphérique SNMP vers LibreNMS (par exemple, pour signaler un incident).

---

## 5. Analyse avec Wireshark

### 5.1. Capturer du trafic SNMP
1. Lancez Wireshark et sélectionnez l’interface réseau de votre VM ou serveur Proxmox.
2. Appliquez le filtre : `udp.port == 161`.
3. Analysez les paquets SNMP échangés entre LibreNMS et les hôtes Proxmox.

### 5.2. Exemple d’analyse
- Requête SNMP : `GET 1.3.6.1.2.1.1.5.0` (nom d’hôte).
- Réponse : `"hyp-stu-131"` (nom configuré sur le serveur).

---

## 6. Conclusion
Cette solution simplifiée permet de surveiller vos hôtes Proxmox avec LibreNMS sans nécessiter des composants complexes comme MariaDB ou Nginx. Elle est idéale pour une infrastructure légère et facile à gérer.

---

## 7. Bibliographie
1. Documentation officielle LibreNMS : https://docs.librenms.org/
2. Documentation SNMP : https://tools.ietf.org/html/rfc1157
3. Proxmox VE Wiki : https://pve.proxmox.com/wiki/Main_Page
