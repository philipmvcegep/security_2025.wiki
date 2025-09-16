# Aspect humain

Dans la sécurité informatique, les algorithmes de chiffrement, le réseau, les attaques et le hacking du code source sont des aspects importants pour sécuriser son entreprise. Sans aucune protection, les données sont vulnérables, tout comme les systèmes. Il faut ainsi se protéger contre plusieurs types d'attaque et de menaces:

## Attaques et menaces  

### 1. Menaces physiques  
- Vol ou destruction d’équipements (ordinateurs, serveurs, disques)  
- Catastrophes naturelles (incendie, inondation, séisme)  
- Intrusion physique (personne non autorisée qui accède aux locaux)  
- Dommages matériels (coupures de courant, surchauffe, vandalisme)  

---

### 2. Menaces non-physiques  
- Cyberattaques : malware, ransomware, phishing, DDoS  
- Intrusions logiques : exploitation de failles, injections SQL, escalade de privilèges  
- Ingénierie sociale : manipulation psychologique pour obtenir des infos (phishing, vishing ('voice-phishing'), faux support technique)  
- Fuites d’informations : erreurs humaines, négligence, mauvaise configuration  

---

### 3. Méthodes de protection  
- **Physique** : contrôle d’accès (badges, caméras), onduleurs, systèmes anti-incendie, sauvegardes hors site  
- **Technique** : firewalls, antivirus/EDR, mises à jour régulières, segmentation réseau, chiffrement  
- **Organisationnel** : politiques de sécurité, sensibilisation du personnel, audits réguliers  
- **Planification** : plan de continuité (PCA), plan de reprise (PRA), tests d’incident  

---

La sécurité informatique s'intéresse à tous ces menaces et encore plus. Par contre, plusieurs négligent l'aspect humain, qui est souvent le nerf de la guerre. Au centre de tout ceci, un sujet semble anodin, mais ne l'est pas du tout: les mots de passe.

# Les mots de passe

## Analogies et principe
Supposons que nous voulons sécuriser une pièce dont l’unique accès est une porte fermée à clé. L’unique clé est en notre possession. Notre pièce est sécurisée tant que nous conservons la clé en lieu sûr.

En informatique la pièce décrite ci-dessus est **votre compte d’utilisateur** et la clé est **votre mot de passe**. Si vous conservez la clé en lieu sûr, votre compte d’utilisateur est protégé (du moins théoriquement).

## Réutilisation des mots de passe
Si vous avez plusieurs pièces à sécuriser, vous devriez utiliser **une clé différente pour chacune d’elles** : si vous perdez une clé, seulement une seule pièce sera en péril.

C’est la même chose avec vos différents comptes d’utilisateur : **utilisez des mots de passe différents pour chacun**. Ainsi la découverte d’un mot de passe par un malfaiteur ne mettra pas en péril tous vos comptes.

Sachant que la majorité des utilisateurs mettent le même mot de passe à plusieurs comptes, les malfaiteurs peuvent ouvrir tous les comptes d’un seul utilisateur lorsqu’ils trouvent un mot de passe.

## Comment les malfaiteurs obtiennent les mots de passe
Les malfaiteurs peuvent obtenir votre mot de passe parce que :

- **Vous l’avez divulgué** (ingénierie sociale, phishing)  
- **Vous l’avez mal protégé** (exposé sur un post-it, fichier non protégé)  
- **Ils l’ont deviné** (mot de passe trop simple)  

### Cas concrets
- **Cas 1 — Ingénierie sociale / phishing** : on vous fait fournir volontairement votre mot de passe (par méconnaissance ou négligence).  
- **Cas 2 — Mauvaise protection physique** : mot de passe écrit sur un papier laissé sur l’écran ou sous le clavier.  
- **Cas 3 — Mot de passe trop simple / brute force** : le malfaiteur essaie des combinaisons jusqu’à trouver la bonne.

## Attaques par force brute
- **Force brute par dictionnaire** : tester des mots issus d’un dictionnaire (mots courants, listes de leaks).  
- **Force brute sans dictionnaire** : tester des combinaisons systématiques (aaa, aab, aac …).  
- **Mitigation** : la plupart des systèmes bloquent ou ralentissent après quelques essais pour limiter ces attaques.

> Remarque : si un attaquant obtient la base de données des mots de passe (même si les mots sont *cachés*), il peut effectuer des attaques hors ligne (without being blocked by attempt limits on the service).

## Deux manières de « cacher » les mots de passe
1. **Chiffrement**  
   - Le mot de passe est chiffré et le résultat est enregistré.  
   - Pour vérifier, on déchiffre et on compare.

2. **Hachage (hashing)**  
   - Le mot de passe est haché et le résultat est enregistré.  
   - Pour vérifier, on hache le mot de passe fourni et on compare les hachés.  
   - Une **fonction de hachage** est *à sens unique* : on ne peut pas revenir à la valeur initiale (pas de fonction inverse).

Le hachage (avec *sel* et un algorithme lent comme bcrypt/Argon2/scrypt) est la **méthode recommandée** pour stocker les mots de passe. Théoriquement on ne peut pas retrouver le mot de passe à partir du haché, mais si l’attaquant possède le haché et la fonction de hachage, il peut tenter un **brute force hors ligne** pour deviner le mot de passe (d’où l’importance de sel + algorithme lent + complexité du mot de passe).

## Attention aux mauvais signaux
**Ne jamais faire confiance** à une entreprise/site qui **vous renvoie votre mot de passe par courriel ou SMS**. Pourquoi ?

- Cela indique qu’ils **stockent probablement les mots de passe en clair** ou de façon réversible (mauvaise pratique).  
- E-mail et SMS sont interceptables (compte mail compromis, SIM swap, etc.).  
- Si leur base est compromise, **vos mots de passe et comptes peuvent être exposés**.  
- La bonne pratique : proposer une **réinitialisation** via un lien temporaire à usage unique (token), pas l’envoi du mot de passe.

---

**Conseils rapides :**
- Utilisez des mots de passe longs et uniques (ou un gestionnaire de mots de passe).  
- Activez la MFA (authentification à facteurs multiples) quand c’est possible.  
- Vérifiez que les services n’envoient jamais votre mot de passe en clair.


# La sécurité des mots de passe

## Est-ce que vos mots de passe sont sécuritaires ?

Afin d’augmenter la sécurité des authentifications, les compagnies se tournent vers les **soft token**. Il s’agit de codes qui changent à un intervalle régulier et qui sont synchronisés avec un serveur de l’entreprise (ou d’une entreprise spécialisée). Ces *tokens* sont demandés **en plus** des mots de passe personnels.

D’autres facteurs sont aussi utilisés (biométrie, codes envoyés sur le cellulaire, etc.) afin d’augmenter la sécurité des mots de passe.

> **Attention :** ces facteurs peuvent créer une fausse impression de sécurité et un relâchement sur l’utilisation de mots de passe complexes.

### Biométrie
L’authentification biométrique est risquée : si le mécanisme est compromis et falsifié, il n’y a pas vraiment de parade (on ne peut pas « changer » ses empreintes). En revanche, si un mot de passe est compromis, on peut simplement le remplacer.

### Vers le Multi-Factor Authentication (MFA)
De plus en plus, on se dirige vers des mécanismes multi-facteurs pour augmenter la sécurité (MFA). On combine typiquement :
- **Ce que l’on connaît** (PIN, mot de passe)  
- **Ce que l’on est** (biométrie : visage, empreinte, voix)  
- **Ce que l’on possède** (clé, carte, token, liste de codes)  
- **Où nous sommes** (géolocalisation, réseau local, etc.)

La plupart du temps, on se contente du **double facteur** (2 facteurs).

---

## Utilisation des mots de passe (exemples & statistiques)
NordPass et des chercheurs ont évalué une base de données publique (~4,3 To) et listé les mots de passe les plus courants :

1. `123456`  
2. `admin`  
3. `12345678`  
4. `123456789`  
5. `1234`  
6. `12345`  
7. `password`  
8. `123`  
9. `Aa123456`  
10. `1234567890`  
11. `1234567`  
12. `123123`  
13. `111111`  
14. `Password`  
15. `12345678910`  
16. `000000`  
17. `admin123`  
18. `1111`  
19. `135424`  
20. `root`

### Combien de temps pour casser ces mots de passe ?
Les attaquants utilisent des outils automatisés (force brute avec ou sans dictionnaire). Il faut comprendre leurs méthodes pour choisir des mots de passe qui résistent.

---

## Cassage de mots de passe — méthodes

### 1. Rainbow table
- Fichier contenant des hachés pré-calculés (MD5, etc.) et leurs mots originaux.
- Très rapide si le haché est présent dans la table, mais couverture limitée.
  
### 2. Attaque par dictionnaire
- On prend des mots d’un dictionnaire (mots courants, leaks) et on compare leurs hachés.
  
### 3. Attaque heuristique
- On applique des transformations aux mots du dictionnaire avant test :
  - Majuscules/minuscules, suffixes (`1`, `12`, `123`), préfixes, suppression de voyelles, substitutions (`o`→`0`, `e`→`3`), inversions, etc.

### 4. Recherche exhaustive (brute force)
- Génération et test de toutes les combinaisons possibles (très long).
- On peut restreindre à sous-ensembles (chiffres seulement, lettres seulement) pour commencer.

**Mitigation** : la plupart des systèmes bloquent ou ralentissent après plusieurs essais pour limiter ces attaques en ligne. Toutefois, si l’attaquant a la base de données de hachés, il peut attaquer **hors ligne** sans ces limitations.

---

## Choix d’un bon mot de passe — règles
- Éviter les mots présents dans les dictionnaires (anglais, français, listes de mots de passe leaks).  
- Privilégier des mots **longs** : plus c’est long, plus c’est difficile à trouver.  
- Utiliser le **plus grand jeu de caractères possible** : majuscules, minuscules, chiffres, ponctuation, caractères spéciaux.

> **Note :** mot de passe *complexe* ≠ mot de passe *compliqué* : il faut rester capable de le retenir ou d’utiliser un gestionnaire de mots de passe.

---

## Exemples chiffrés (complexité / temps de cassage)

- **3 chiffres** : 10³ = 1 000 possibilités. À 10 000 essais/s → ≤ 0.1 s.  
- **8 chiffres** : 10⁸ = 100 millions → à 10 millions essais/s → ≈ 10 s.  
- **Jeu de 62 caractères** (chiffres + lettres) : pour longueur 8 → 62⁸ ≈ 2.18×10¹⁴ (≈ 218 trillions). À GPU puissant cela reste atteignable en heures selon la config.
- **Avec 94 caractères (ajout signes spéciaux)** : 94⁸ ≈ 6×10¹⁵ → plusieurs dizaines d’heures sur GPU haut de gamme.
- Allonger la longueur (9, 10+ caractères) augmente massivement la difficulté (années, décennies).

### Outils GPU / puissance
- Logiciels comme **hashcat** (ou autres) exploitent les GPU ; entraînent des vitesses très élevées (milliards d’essais/s avec plusieurs GPU).
- Services cloud (AWS avec A100) augmentent aussi le risque.

---

## Définition d’un mot de passe complexe
Un mot de passe **complexe** (recommandé) contient :
- Au moins un chiffre  
- Au moins une lettre majuscule  
- Au moins une lettre minuscule  
- Au moins un caractère spécial/punctuation  
- Longueur minimale recommandée : **≥ 10** (certains exigent 8, d’autres 14)

Un mot de passe complexe doit rester mémorisable ou être généré/storé par un **gestionnaire de mots de passe**.

---

## Astuces pour construire des mots de passe
- Mélanger éléments familiers + motif : ex. code postal + initiales + ponctuation.  
  - Exemple : `H1A.1A1Ma!p` (variante basée sur un CP et motif).
- Utiliser un mot + motif récurrent : ex. `D0g$1.00;D0g$1.00;` (mot modifié + motif répété).
- Préférer les **phrases de passe** (passphrases) : plusieurs mots aléatoires, plus faciles à retenir et très résistantes.

---

## Conclusion / recommandations
- Utiliser **mots de passe longs et uniques** (gestionnaire recommandé).  
- Activer **MFA** quand c’est possible.  
- Préférer hashing sécurisé (bcrypt/Argon2/scrypt) côté serveur avec sel et coûts adaptés.  
- Sensibiliser les utilisateurs aux risques (réutilisation, phishing).  


