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

VM | Rôle | Configuration IP
-- | -- | -- 
Kali A | Attaquant | 192.168.10.10
Kali B | Victime | 192.168.10.20 
Linux C | Routeur / Gateway | 192.168.10.1 


## Configuration du Routeur (Linux C)

Sur la machine Linux C, exécutez ces commandes pour en faire la passerelle (Gateway) de votre laboratoire. Remplacez <interface_name> par le nom de l'interface (ex : eth0, ens33).

```python
#Assigner l'adresse IP statique (La Gateway)
sudo ip addr add 192.168.10.1/24 dev <interface_name>
sudo ip link set dev <interface_name> up

#ACTIVER le transfert IP (Le rôle de Routeur)
sudo sysctl -w net.ipv4.ip_forward=1
```

## Configuration de l'Attaquant et de la Victime (Kali A & Kali B)

Sur les machines Kali A (Attaquant) et Kali B (Victime), vous devez effectuer deux étapes principales :

- 1. Assigner l'adresse IP statique spécifiée pour la VM.

- 2. Définir la machine Linux C (Routeur) comme la passerelle par défaut (default gateway).

### Configuration de la Victime (Kali B: 192.168.10.20)

Pour la victime, exécutez ces commandes dans le terminal (remplacez <interface_name> par le nom de l'interface réseau, par exemple eth0):
```bash
#1. ASSIGNER l'adresse IP statique (192.168.10.20/24)
sudo ip addr add 192.168.10.20/24 dev <interface_name>
sudo ip link set dev <interface_name> up

#2. DÉFINIR la passerelle par défaut (Le Routeur Linux C)
sudo ip route add default via 192.168.10.1 dev <interface_name>
```

### Configuration de l'Attaquant (Kali A: 192.168.10.10)

Pour l'attaquant, les commandes sont similaires pour l'IP, mais le rôle de cette machine nécessite une étape supplémentaire et cruciale pour que l'attaque MITM réussisse : l'activation du transfert IP.

- 1. Assigner l'adresse IP statique.

- 2. Définir la passerelle par défaut.

- 3. Activer le transfert IP (pour rediriger le trafic intercepté).

```bash
#1. ASSIGNER l'adresse IP statique (192.168.10.10/24)
sudo ip addr add 192.168.10.10/24 dev <interface_name>
sudo ip link set dev <interface_name> up

#2. DÉFINIR la passerelle par défaut (Le Routeur Linux C)
sudo ip route add default via 192.168.10.1 dev <interface_name>

#3. ACTIVER le transfert IP (INDISPENSABLE pour un MITM)
#Cela permet à l'Attaquant de transférer les paquets entre la Victime et le Routeur.
sudo sysctl -w net.ipv4.ip_forward=1
```

Pour que l'attaque MITM fonctionne, la machine Attaquant (Kali A) doit non seulement empoisonner les caches ARP, mais aussi être capable de transférer les paquets reçus.

- Sans sudo sysctl -w net.ipv4.ip_forward=1, l'attaquant recevra le trafic de la victime et du routeur, mais le bloquera car son noyau ne sait pas quoi faire avec le trafic qui ne lui est pas destiné. La connexion entre la victime et le routeur sera interrompue (attaque "Denial of Service" involontaire).

- Avec le transfert IP activé, l'attaquant se comporte comme un vrai routeur. Il reçoit un paquet de la victime destiné au routeur, enregistre le paquet (sniffing), puis le transmet au routeur, et vice-versa.

C'est cette étape qui transforme l'interception en une attaque Man-in-the-Middle complète, permettant le sniffing sans interrompre la communication.

## Lancement de l'Attaque MITM sur Kali A

Pour réussir l'attaque, vous devez exécuter simultanément le script d'empoisonnement (pour maintenir l'attaque) et le script de sniffing (pour capturer les données).

### Le Script d'Empoisonnement ARP (arp_poison.py)

Ce script envoie en boucle de fausses réponses ARP pour tromper la Victime (B) et le Routeur (C).

- Rôle : Continuellement mettre à jour les caches ARP des deux cibles.

- Terminal : Terminal 1 sur Kali A.

```bash
# Lancer le script d'empoisonnement en arrière-plan ou dans un terminal dédié
# Le script doit prendre l'IP de la Victime et l'IP du Routeur en arguments.
python3 arp_poison.py --target 192.168.10.20 --gateway 192.168.10.1 <interface_name>
```

2. Le Script de Sniffing de Trafic (traffic_sniff.py)

Ce script capture tous les paquets qui transitent par la machine Attaquant après l'empoisonnement ARP.

- Rôle : Intercepter et afficher le trafic (par exemple, les identifiants de connexion HTTP).

- Terminal : Terminal 2 sur Kali A.

```bash
# Lancer le script de sniffing dans un deuxième terminal
# Le script écoute tout le trafic sur l'interface réseau concernée.
python3 traffic_sniff.py <interface_name>
```

### Scénario de Test et Commandes

Une fois les deux scripts lancés sur Kali A, l'Attaquant est en position MITM.

#### Sur Kali A (L'Attaquant)

Ouvrez deux terminaux et exécutez les scripts

#### Sur Kali B (La Victime)

Pour générer du trafic à intercepter (par exemple, des paquets HTTP non chiffrés) :

Vérification ARP : Vérifiez le cache ARP. Vous devriez voir l'adresse MAC de l'Attaquant (A) associée à l'IP du Routeur (C).
   
```bash
arp -a
```

Générer des Paquets : Envoyez un paquet vers l'extérieur (qui passera par le Routeur C).

```bash
# Exemple : Ping vers le routeur (vérification de la connectivité)
ping 192.168.10.1 -c 3

# Exemple : Tentative de connexion (génère le trafic HTTP/TCP)
# Si le Routeur C est configuré pour accéder à internet, la victime peut naviguer
# ou utiliser des outils comme telnet/curl vers un site non HTTPS.
```


Résultat attendu : Les paquets envoyés par la Victime (Kali B) vers le Routeur (Linux C) transiteront par Kali A, et le Terminal 2 de Kali A affichera le contenu des paquets sniffés.

## Configurations additionnelles pour la passerelle et protocole HTTP/S:

### 1. Obtention d'une IP valide de votre routeur physique via DHCP (eth1)
sudo dhclient eth1

### 2. ACTIVER le transfert IP (Rôle de Routeur)
sudo sysctl -w net.ipv4.ip_forward=1

### 3. ACTIVER le Masquerading (NAT) pour la sortie Internet via eth1
sudo iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE

### 4. Autoriser le trafic à traverser le routeur
sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
sudo iptables -A FORWARD -i eth1 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT
