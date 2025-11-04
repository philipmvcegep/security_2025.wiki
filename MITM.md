# Laboratoire MITM : Empoisonnement ARP et Sniffing de Trafic (Scapy)


Ce laboratoire est conçu pour démontrer une attaque d'interception de trafic (Man-in-the-Middle ou MITM) en exploitant la faiblesse du protocole ARP.

## 1. Le Protocole ARP (Address Resolution Protocol)
L'ARP est un protocole de la couche 2 (liaison de données) utilisé par les ordinateurs pour faire correspondre une adresse IP (Couche 3) à une adresse MAC (Couche 2) sur un réseau local.

Processus Normal : La machine A demande : "Qui a l'IP 192.168.10.1 ? Dites-le-moi." La machine B (le routeur) répond : "C'est moi ! Mon adresse MAC est FF:FF:FF:F1." La machine A met cette information en cache.

## 2. L'Attaque (Empoisonnement)
L'empoisonnement ARP (ou ARP Spoofing) consiste à envoyer des fausses réponses ARP pour manipuler le cache ARP des cibles.

Objectif : Faire croire à la Victime que l'adresse MAC du Routeur est celle de l'Attaquant. Et faire croire au Routeur que l'adresse MAC de la Victime est celle de l'Attaquant.

Résultat : Tout le trafic entre la Victime et le Routeur est redirigé pour transiter physiquement par la machine de l'Attaquant, créant une position MITM.

# Configuration du Laboratoire Isolé et Sécurisé

Pour garantir la stabilité du réseau partagé, vous devez utiliser trois machines virtuelles connectées à un Réseau Interne (Host-Only ou Réseau Interne).

VM,Rôle,Configuration IP,Adaptateur Réseau
Kali A,Attaquant,192.168.10.10,Réseau Interne (Exemple : mitm_lab)
Kali B,Victime,192.168.10.20,Réseau Interne (Exemple : mitm_lab)
Linux C,Routeur / Gateway,192.168.10.1,Réseau Interne (Exemple : mitm_lab)

## 2. Configuration du Routeur (Linux C)

Sur la machine Linux C, exécutez ces commandes pour en faire la passerelle (Gateway) de votre laboratoire. Remplacez <interface_name> par le nom de l'interface (ex : eth0, ens33).

'''python
#Assigner l'adresse IP statique (La Gateway)
sudo ip addr add 192.168.10.1/24 dev <interface_name>
sudo ip link set dev <interface_name> up

#ACTIVER le transfert IP (Le rôle de Routeur)
sudo sysctl -w net.ipv4.ip_forward=1
'''

## 3. Configuration de l'Attaquant et de la Victime (Kali A & Kali B)
Sur les machines Kali A et Kali B, configurez votre propre IP et définissez Linux C comme la passerelle par défaut.