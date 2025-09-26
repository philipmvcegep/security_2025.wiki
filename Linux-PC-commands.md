# Linux Sécurité & Surveillance

## Processus & Services
```bash
# Lister tous les processus en cours (détaillés)
ps aux a --sort=-%mem

# Obtenir un processus spécifique par nom
pgrep (-a) (-f) firefox # f: tous les PIDs dans la ligne de commande a: détails
pidof firefox  # fichiers binaires

# Tuer un processus par nom ou PID
pkill -9 firefox (-15 est poli, -9 tue, -19 pause et -18 reprend)
kill -9 <PID>

# Lister tous les services et leur statut (systemd)
systemctl list-unit-files --type=service
systemctl status ssh

# Démarrer ou arrêter un service
sudo systemctl start ssh # systemctl est un daemon qui contrôle les services en arrière-plan
sudo systemctl stop ssh
```

## Réseau
```bash
# Lister toutes les connexions TCP actives et ports à l'écoute
sudo ss -tulnp

# Version classique netstat (si installé)
sudo netstat -tulnp

# Recherche DNS
dig google.com A
nslookup google.com
host google.com

# Associer PID à processus
ls -l /proc/<PID>/exe # /proc est un lien symbolique (symlink) -> on retrouve le vrai fichier
```

## Démarrage automatique et persistence
```bash
# Vérifier les entrées d'autostart spécifiques à l'utilisateur
ls ~/.config/autostart/
# il est possible que le dossier ne soit pas encore créé pour le user.

# Vérifier l'autostart global
ls /etc/xdg/autostart/

# Tâches cron (méthode de persistence / tâches planifiées)
crontab -l
sudo crontab -l
ls /etc/cron.* # tâches exécutées quotidiennement, hebdo, etc. 

# Ajouter une tâche cron (script au démarrage)
(crontab -l 2>/dev/null; echo "@reboot /usr/bin/gedit") | crontab -
```

## Fichiers et hachage
```bash
# Lister fichiers dans un répertoire avec taille
ls -lh /etc

# Obtenir hash SHA256 d'un fichier
sha256sum /bin/ls
```

## Règles de pare-feu

```bash
# Lister règles pare-feu (iptables)
sudo iptables -L -v -n

# certains systèmes utilisent nftables
sudo nft list ruleset

# Avec ufw
sudo ufw status verbose

# si inactif
sudo ufw enable

# Autoriser port TCP 22 entrant
sudo ufw allow 22/tcp

# Supprimer règle
sudo ufw delete allow 22/tcp
```
## Journaux système 
```bash
# Voir journaux système (systemd journal)
journalctl -n 20
journalctl -u ssh --since "10 min ago"
# pour trouver les unités de systemd
systemctl list-units --type=service


# Voir authentifications (connexions, sudo)
sudo tail -f /var/log/auth.log  
```

## Équivalent Registre Windows

Linux n’a pas de registre centralisé. Les configurations sont dans des fichiers texte :

- Système global : /etc/

- Spécifique utilisateur : fichiers cachés ~/.config/, ~/.bashrc, etc.

- Démarrage : /etc/systemd/system/, /etc/init.d/, crontab.

## Pare-feu (Linux)

- iptables ou nftables (bas-niveau).

- ufw 

Concepts identiques : règles entrantes vs sortantes (outbound rules vs inbound rules)

## Visualisation des Événements

Pas de GUI comme Event Viewer, mais logs dans :

- /var/log/syslog

- /var/log/auth.log

- /var/log/kern.log

Utiliser journalctl pour les consulter.

## Équivalent Sysmon

Outils Linux similaires :

- auditd → surveille syscalls, connexions, fichiers.

- sysdig → surveillance processus + appels système.

- falco → moteur de règles basé sur sysdig.

- psacct/acct → suivi des processus.


## Exemple autitd
```bash
# Installer et activer
sudo apt install auditd -y
sudo systemctl enable --now auditd

# Lister règles audit
sudo auditctl -l

# Ajouter règle : surveiller /etc/passwd
sudo auditctl -w /etc/passwd -p war -k passwd_changes

# Consulter journaux
sudo ausearch -k passwd_changes # regarde quand le dossier /etc/passwd a été accédé.
```
## Exemple acct
```bash
# résumé des commandes: nombre d’exécutions, temps CPU total et commandes.
sudo sa

# dernières commandes exécutées
sudo lastcomm
```