# TechWise
# 📞 Projet : Refonte Stratégique de l'Infrastructure VoIP - CyberSadiver

## 📝 Présentation du Projet
[cite_start]Ce projet consiste en la refonte complète de l'infrastructure de téléphonie sur IP (VoIP) pour l'ESN **CyberSadiver** à la suite de l'intégration des équipes de l'agence **TechWise**. [cite_start]L'objectif est de fournir une solution unifiée, sécurisée et segmentée logiquement entre la division "Services" et la division "Conseil".

[cite_start]**Contrainte majeure :** Déploiement sur un serveur unique **FreePBX hébergé sur Raspberry Pi**.

---

## 🏗️ Architecture Technique

### 1. Plan de Numérotation
[cite_start]Le plan a été conçu pour être logique, évolutif et permettre l'identification immédiate du service.

#### Extensions des Utilisateurs
| Division | Service / Rôle | Effectif | Extensions |
| :--- | :--- | :--- | :--- |
| **Services** | Accueil Principal | 2 | 101-102 |
| | Support Technique (N1) | 3 | 111-113 |
| | Responsable Support (N2) | 1 | 115 |
| | Service Commercial | 4 | 121-124 |
| | Service Comptabilité | 2 | 131-132 |
| | Direction | 2 | 141-142 |
| | Salle "Alpha" | 1 | 150 |
| **Conseil** | Accueil Secondaire | 1 | 201 |
| | Équipe Conseil | 5 | 211-215 |
| | Responsable Division | 1 | 220 |
| | Salle "Beta" | 1 | 250 |

[cite_start][cite: 2]

#### Ressources Système
| Type de ressource | Nom | Extension / ID |
| :--- | :--- | :--- |
| **SVI** | Standard Principal | 500 |
| **SVI (Sous-menu)** | Menu Conseil | 501 |
| **File d'attente** | Support Technique | 800 |
| **File d'attente** | Service Commercial | 801 |
| **File d'attente** | Suivi de Projet (Conseil) | 802 |
| **Conférence** | Direction (Admin PIN) | 900 |
| **Conférence** | Projet (User PIN) | 901 |

[cite_start][cite: 2]

---

## ⚙️ Logique de Flux : Support Technique (File 800)
[cite_start]Le flux pour le support technique suit une logique d'escalade stricte:
1. [cite_start]**SVI :** L'appelant choisit l'option 1.
2. [cite_start]**File d'attente :** Stratégie `rrmemory` (répartition équitable) avec enregistrement systématique et annonces toutes les 60 secondes.
3. [cite_start]**Escalade :** Après 3 minutes sans réponse des agents N1, l'appel est dirigé vers le responsable N2 (Ext. 115).
4. [cite_start]**Sortie :** Transfert vers la messagerie vocale dédiée en cas d'échec global.

### Justifications Techniques
* [cite_start]**Files d'attente :** Préférées aux groupes de sonnerie pour gérer la patience (musique) et la position de l'appelant.
* [cite_start]**Time Conditions :** Gestion automatique de la pause déjeuner (12h30-14h00) avec déroutement vers l'accueil.

---

## 🔒 Sécurité et Hardening

### 🛡️ Firewall (iptables)
[cite_start]Configuration du pare-feu pour limiter l'accès au réseau local uniquement:
```bash
# Autoriser le trafic interne et local
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT
````
###🚫 Défense Active (Fail2Ban)
Mise en œuvre de Fail2Ban pour contrer les attaques par force brute sur les extensions SIP.


Preuve d'efficacité : Bannissement automatique de l'IP 172.19.2.58 après plusieurs échecs d'authentification.


Commande d'audit : sudo fail2ban-client status asterisk.

# Bloquer tout le reste (Politique DROP)
sudo iptables -P INPUT DROP

###✅ Rapport de Validation (Tests)
| ID | Scénario | Résultat Attendu | Statut |
| :--- | :--- | :--- | :--- |
| **T1** | Appel hors horaires | Message d'indisponibilité + Messagerie | [cite_start]**Conforme** [cite: 63, 64, 80] |
| **T2** | SVI sans touche | Transfert auto vers l'Accueil Principal après 8s | [cite_start]**Conforme** [cite: 63, 81, 85] |
| **T3** | Appel Conseil | Sonnerie simultanée Accueil 2 + Responsable Div. | [cite_start]**Conforme** [cite: 63, 107] |
| **T4** | Mode Urgence | Activation via *280 + Message de service immédiat | [cite_start]**Conforme** [cite: 63, 117, 122] |


###📘 Guide Utilisateur (Codes Fonctions)
#Parcage d'appel : Transférer vers le 70 pour mettre en attente globale. Reprendre l'appel en composant le numéro de l'emplacement (ex: 71).


#Mode d'Urgence : Composer le *280 (depuis l'accueil) pour activer la fermeture exceptionnelle.

#Conférences :

Salle Direction (900) : Code PIN 1234 (Admin).

Salle Projet (901) : Code PIN 123 (User).


Développé par : Enzo & Idriss 
