# 🌐 Lab réseau - Inter-VLAN Routing

---

## 🎯 Objectif

Mettre en place une communication entre deux VLAN à l’aide d’un routeur.

---

## 🧱 Topologie

* 2 PC
* 1 switch
* 1 routeur

👉 Schéma du réseau :

![Topologie réseau](topologie-inter-vlan.png)

---

## 🌐 Plan d’adressage

### VLAN 10

* PC1 : 192.168.10.10 /24
* Passerelle : 192.168.10.254

### VLAN 20

* PC2 : 192.168.20.10 /24
* Passerelle : 192.168.20.254

---

## ⚙️ Configuration

### 🔹 Switch

#### Création des VLAN

vlan 10
name VLAN10

vlan 20
name VLAN20

---

#### Attribution des ports

interface fastethernet 0/1
switchport mode access
switchport access vlan 10

interface fastethernet 0/2
switchport mode access
switchport access vlan 20

---

#### Configuration du trunk

interface fastethernet 0/24
switchport mode trunk

👉 Le trunk permet de transporter plusieurs VLAN vers le routeur.

---

### 🔹 Routeur (Router-on-a-Stick)

interface gigabitethernet 0/0/0
no shutdown

---

#### VLAN 10

interface gigabitethernet 0/0/0.10
encapsulation dot1Q 10
ip address 192.168.10.254 255.255.255.0

---

#### VLAN 20

interface gigabitethernet 0/0/0.20
encapsulation dot1Q 20
ip address 192.168.20.254 255.255.255.0

---

## 🧪 Tests

### 🔹 Vérification configuration IP

👉 Exemple de configuration d’un poste :

![Configuration IP PC1](config-ip-pc1.png)

---

### 🔹 Test de communication

* Ping PC1 → PC2
  ✔ Fonctionnel

👉 Résultat :

![Test ping inter-vlan](test-ping-inter-vlan.png)

---

## ❗ Problèmes rencontrés

* Absence de trunk entre le switch et le routeur
  → aucune communication possible entre VLAN

---

## 🔧 Solution

* Configuration du port en mode trunk
  → permet le transport des VLAN vers le routeur

---

## 📈 Résultat

Les VLAN sont correctement isolés et peuvent communiquer via le routeur.

---

## 💼 Utilité en entreprise

* Segmentation des services (RH, IT, Comptabilité)
* Amélioration de la sécurité
* Réduction du trafic réseau
* Meilleure organisation

---

## 🧠 Résumé simple

VLAN → isole les réseaux
TRUNK → transporte les VLAN
ROUTEUR → permet la communication

---

## 📁 Fichiers

* lab-inter-vlan-routing.pkt
* topologie-inter-vlan.png
* config-ip-pc1.png
* test-ping-inter-vlan.png

---

## 🧾 Sources / outils utilisés

* Cisco Packet Tracer
* Cisco IOS CLI
* Documentation personnelle issue du lab
