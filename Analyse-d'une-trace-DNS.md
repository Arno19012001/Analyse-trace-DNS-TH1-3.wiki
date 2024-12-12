# Objectifs : 

Cette analyse montre un échange DNS et illustre les concepts du protocole DNS : fonctionnement, hiérarchie, rôle des serveurs, et enregistrements dans le but de valider la compétence théorique TH1-3.

## Capture d'écran de la trace DNS : 

Voici une capture Wireshark effectué sur GNS3. J'ai fait la capture entre le switch et le resolver. J'ai ensuite fait un ping www.google.com sur le poste de direction.

![Capture d'écran 2024-12-12 165613](https://github.com/user-attachments/assets/ff7b6b65-cffd-429a-87cf-00fab1b17e06)

## Rapport d'analyse Wireshark : Protocole DNS

### 1. Échange DNS Intéressant
Dans la capture, nous identifions un échange DNS où le client (adresse IP : 192.168.0.10) effectue une requête pour le domaine `www.google.com`. Cet échange est intéressant car il illustre clairement la résolution de noms DNS, impliquant plusieurs types de serveurs (root, TLD, et authoritative).

---

### 2. Étapes de l’Échange DNS

#### a) Requête initiale
1. **Requête DNS du client (No. 3)** :
   - Domaine demandé : `www.google.com`
   - Type de requête : A (adresse IPv4)
   - Protocole : UDP

2. **Requête supplémentaire (No. 4)** :
   - Domaine demandé : `www.google.com`
   - Type de requête : AAAA (adresse IPv6)

#### b) Processus récursif
1. **Contact du serveur racine (Root)** :
   Le client interroge les serveurs root pour obtenir les informations NS (serveurs de noms) de la zone .com (paquets No. 7 et 9).
2. **Contact du TLD** :
   - Les serveurs TLD (.com) fournissent les informations NS pour `google.com` (paquets No. 11 et 13).
3. **Contact du serveur autoritatif** :
   - Les serveurs de `google.com` fournissent les enregistrements A et AAAA correspondant (paquets No. 17 et 18).

#### c) Réponse au client
1. **Réponse finale (No. 17)** :
   - Adresse IPv4 : 142.250.179.196
2. **Réponse finale (No. 18)** :
   - Adresse IPv6 : 2a00:1450:400e:803::2004

---

### 3. Rôles des Machines Intervenantes

- **Client (192.168.0.10)** : Génère les requêtes DNS pour résoudre le domaine `www.google.com`.
- **Serveurs Root (No. 7)** : Fournissent les informations NS pour le domaine de premier niveau (.com).
- **Serveurs TLD (No. 11)** : Fournissent les informations NS pour `google.com`.
- **Serveurs Autoritatifs (No. 17)** : Fournissent les adresses IP (A et AAAA) de `www.google.com`.

---

### 4. Champs d’En-Tête DNS

#### Exemple : Paquet No. 3 (requête initiale)
- **Identification** : 0x1764 (identifie la requête).
- **Flags** : 0x0100 (requête standard, sans récursion).
- **Questions** :
  - Domaine : `www.google.com`
  - Type : A (adresse IPv4)
- **Réponses** : Non présent dans ce paquet.

#### Exemple : Paquet No. 17 (réponse finale)
- **Identification** : 0x1764 (fait correspondre à la requête initiale).
- **Flags** : 0x8180 (réponse standard, avec récursion).
- **Questions** :
  - Domaine : `www.google.com`
  - Type : A
- **Réponses** :
  - 142.250.179.196

**Exemple de capture d'écran dans laquelle on peut voir les différentes en-têtes : **
Attention, cette capture est différente de celle utilisée pour toute l'analyse. Elle est juste utilisée ici à titre d'exemple.

![Capture d'écran 2024-12-12 210553](https://github.com/user-attachments/assets/c36f68c1-da8a-4a01-b661-88f04315d5c3)

---

### 5. Protocole Transport et Ports Utilisés

- **Protocole Transport** : UDP est utilisé par défaut car il est rapide et léger.
- **Port Source** : Aléatoire (client).
- **Port Destination** : 53 (serveur DNS).
- **Justification** :
  - UDP est idéal pour les échanges courts comme les requêtes DNS. TCP est utilisé uniquement si la réponse dépasse 512 octets ou en cas d’échec de transmission.

---

### 6. Requêtes Itératives dans la Hiérarchie DNS

Dans la trace, le processus itératif est visible :
1. **Serveur racine** (Root, No. 7 et 9) : Retourne les serveurs TLD (.com).
2. **Serveur TLD** (No. 11 et 13) : Retourne les serveurs de noms pour `google.com`.
3. **Serveur autoritatif** (No. 17 et 18) : Retourne les enregistrements finaux pour `www.google.com`.

Chaque niveau est interrogé jusqu’à atteindre un serveur autoritatif.

---

### 7. Différence entre Zone et Domaine

- **Domaine** : Représente un nom hiérarchique, comme `google.com`.
- **Zone** : Une partie de la structure DNS gérée par un serveur de noms. Par exemple, `google.com` peut être une zone gérée par plusieurs serveurs autoritatifs.

#### Schéma :
- Domaine : `www.google.com`.
- Zone : Informations DNS associées à `google.com` (NS, A, AAAA, etc.). Exemple : `mail.google.com`

---

### 8. Protocole DNS et Rôles des Serveurs

#### Rôles Identifiés :
1. **Serveur Racine** : Point de départ pour les recherches DNS (No. 7).
2. **Serveur TLD (.com)** : Fournit les détails NS pour les domaines sous `.com` (No. 11).
3. **Serveur Autoritatif** : Fournit les réponses finales pour `www.google.com` (No. 17).
4. **Résolveur** : Intermédiaire entre le client et la hiérarchie DNS.

---

### 9. Types de Resource Records (RR)

#### Exemples dans la Trace :
1. **A (Address)** :
   - Enregistrements IPv4 pour `www.google.com` (142.250.179.196).
2. **AAAA (IPv6 Address)** :
   - Enregistrements IPv6 pour `www.google.com` (2a00:1450:400e:803::2004).
3. **NS (Name Server)** :
   - Fournit les informations des serveurs de noms (e.g., `ns1.google.com`).
4. **PTR (Pointer)** :
   - Utilisé pour les recherches inversées (e.g., résolution de 196.179.250.142 en nom de domaine).

---

### Conclusion
Cette analyse met en évidence un échange DNS complet et illustre les interactions entre les différents niveaux de la hiérarchie DNS.









