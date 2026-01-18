# TP : Attaque Man-in-the-Middle par ARP Poisoning

## 🎯 Objectifs du travail
- Comprendre le fonctionnement du protocole ARP.
- Mettre en évidence la vulnérabilité du protocole ARP.
- Réaliser une attaque Man-in-the-Middle par empoisonnement ARP.
- Intercepter et analyser le trafic réseau entre une machine et sa passerelle.

## 🛠 Technologies utilisées
- Linux Ubuntu
- Outil d’attaque : Ettercap
- Outil d’analyse : Wireshark
- Réseaux TCP/IP
- Protocole ARP
- VirtualBox

## ▶ Instructions pour exécuter le projet
1. Mettre à jour le système.
2. Installer les outils Ettercap et Wireshark.
3. Activer la capture de paquets pour les utilisateurs non root.
4. Lancer Wireshark et appliquer le filtre `arp`.
5. Lancer l’attaque ARP Spoofing avec Ettercap.
6. Observer les paquets ARP (Request / Reply).
7. Tester la connectivité avec la commande `ping`.
8. Vérifier la réussite de l’attaque et l’interception du trafic.

## 👤 Réalisé par
- Chaymae Noughou  
(Travail individuel)
