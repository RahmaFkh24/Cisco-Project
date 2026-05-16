<div align="center">

# 📡🌐 Projet Réseau — DHCP | DNS | HTTP | MAIL

### 🔥 Simulation complète d’un réseau multi-services avec Cisco Packet Tracer

<img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Network-Cisco%20Packet%20Tracer-blue?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Services-DHCP%20%7C%20DNS%20%7C%20HTTP%20%7C%20MAIL-orange?style=for-the-badge"/>

</div>

---

## 🎯 Objectif du projet

Ce projet a pour objectif de simuler une infrastructure réseau complète en utilisant **Cisco Packet Tracer**, incluant plusieurs services essentiels :

- ⚙️ Attribution automatique des adresses IP (DHCP)
- 🌍 Résolution de noms de domaine (DNS)
- 🌐 Hébergement de site web (HTTP)
- 📧 Service de messagerie (MAIL - SMTP / POP3)
- 🔀 Communication entre réseaux via routage

---

## 🧠 Architecture du réseau

### 🖥️ Serveurs

| Service | Adresse IP |
|--------|------------|
| DHCP | 192.168.2.2 |
| DNS | 192.168.2.3 |
| HTTP | 192.168.2.4 |
| MAIL | 192.168.2.5 |

---

### 💻 Clients

- PC0
- PC1
- PC2
- PC3

✔ Tous configurés en mode DHCP

---

## 🌐 Domaine DNS


www.reseau_informatique.com
www.entreprise.local


---

## ⚙️ Configuration des services

---

### 📡 DHCP (Dynamic Host Configuration Protocol)

✔ Attribution automatique des adresses IP  
✔ Gestion de plusieurs réseaux (LAN1 / LAN2)  
✔ Exclusion des adresses réservées  

**Pools configurés :**

- LAN1 → 192.168.1.0/24  
- LAN2 → 192.168.2.0/24  

✔ Passerelle automatique  
✔ Serveur DNS distribué automatiquement  

---

### 🌍 DNS (Domain Name System)

✔ Résolution des noms de domaine en adresses IP  

**Enregistrements configurés :**

```txt
www.entreprise.local → 192.168.2.4
dhcp.entreprise.local → 192.168.2.2
dns.entreprise.local → 192.168.2.3

✔ Test via nslookup

🌐 HTTP Server

✔ Serveur web actif
✔ Page HTML personnalisée

Accès via navigateur :

http://www.entreprise.local

✔ Affichage du site web depuis tous les PC du réseau

📧 MAIL Server

✔ Configuration serveur de messagerie
✔ Création de comptes utilisateurs
✔ Tests d’envoi et réception d’emails

Protocoles utilisés :

SMTP (envoi)
POP3 (réception)
🔀 Routage réseau

✔ Routeur R1 configuré :

LAN1 → 192.168.1.1
LAN2 → 192.168.2.1

✔ Communication entre réseaux activée
✔ Vérification par ping réussie

🧪 Tests réalisés

✔ Attribution automatique des IP (DHCP)
✔ Résolution DNS (nslookup)
✔ Accès HTTP via navigateur
✔ Envoi et réception de mails
✔ Communication inter-réseaux
✔ Analyse du processus DHCP (Discover → Offer → Request → Ack)

📸 Captures d’écran

📁 Dossier recommandé :

/screenshots
Inclure :
Topologie réseau complète
Configuration routeur
DHCP en fonctionnement
DNS resolution
Page web HTTP
Tests MAIL
Simulation Packet Tracer
📊 Résultat final

✔ Réseau multi-services fonctionnel
✔ Communication entre plusieurs LAN
✔ Services DHCP / DNS / HTTP / MAIL opérationnels
✔ Accès aux ressources via noms de domaine
✔ Infrastructure complète type entreprise

🚀 Améliorations possibles
🔐 Sécurité réseau (ACL / Firewall)
🧩 VLAN segmentation
☁️ Intégration cloud
🔍 Monitoring réseau
📡 Serveur FTP
🔐 Administration SSH
👨‍💻 Auteur

Projet réalisé dans le cadre d’un TP Réseaux avec Cisco Packet Tracer

📜 Licence

Projet éducatif — libre d’utilisation
