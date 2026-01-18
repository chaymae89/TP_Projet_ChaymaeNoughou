# TP : DHCP (Dynamic Host Configuration Protocol)

## 🎯 Objectifs du travail
- Comprendre le rôle du protocole DHCP.
- Installer et configurer un serveur DHCP.
- Attribuer automatiquement des adresses IP aux machines du réseau.
- Vérifier le bon fonctionnement de l’attribution dynamique des adresses.

## 🛠 Technologies utilisées
- Linux Ubuntu
- Serveur DHCP : isc-dhcp-server
- Réseaux TCP/IP
- VirtualBox
- Commandes Linux

## ▶ Instructions pour exécuter le projet

1. Installer le serveur DHCP :
```bash
sudo apt install isc-dhcp-server
2. Configurer le fichier DHCP :
```bash
sudo nano /etc/dhcp/dhcpd.conf
```
Exemple de configuration :
subnet 192.168.100.0 netmask 255.255.255.0 {
  range 192.168.100.100 192.168.100.200;
  option routers 192.168.100.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 8.8.4.4;
  default-lease-time 600;
  max-lease-time 7200;
}
3. Spécifier l'interface réseau pour le serveur DHCP :
```bash
sudo nano /etc/default/isc-dhcp-server
```
Ajouter :
INTERFACESv4="enp0s3"
4. Démarrer et activer le service DHCP :
```bash
sudo systemctl start isc-dhcp-server
sudo systemctl enable isc-dhcp-server
sudo systemctl status isc-dhcp-server
```
5. Sur la machine cliente, renouveler l’adresse IP :
```bash
sudo dhclient -r
sudo dhclient
```
6. Vérifier l’adresse IP reçue :
```bash
ip addr
```
7. Tester la connectivité :
```bash
ping 8.8.8.8
```
Réalisé par

Chaymae Noughou