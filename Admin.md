# Infrastructure VPS — Documentation Technique
 
> Documentation complète de l'infrastructure virtuelle : hyperviseur physique et machines virtuelles hébergées.
 
![Dernière mise à jour](https://img.shields.io/badge/mise_à_jour-Mai_2026-blue?style=flat-square)
![Statut](https://img.shields.io/badge/statut-production-green?style=flat-square)
![Hyperviseur](https://img.shields.io/badge/hyperviseur-Proxmox_VE-orange?style=flat-square)
![VPS](https://img.shields.io/badge/VPS-5_actifs-informational?style=flat-square)
 
---
 
## Table des Matières
 
- [Vue d'ensemble](#vue-densemble)
- [Hyperviseur](#hyperviseur)
- [Inventaire des VPS](#inventaire-des-vps)
- [Détail des VPS](#détail-des-vps)
- [Réseau](#réseau)
- [Sécurité](#sécurité)
- [Procédures](#procédures)
- [Supervision](#supervision)
- [Contacts](#contacts)
---
 
## Vue d'ensemble
 
```
                        ┌─────────────────┐
                        │    INTERNET     │
                        └────────┬────────┘
                                 │
                        ┌────────▼────────┐
                        │  ROUTEUR / FW   │
                        │  [IP Publique]  │
                        └────────┬────────┘
                                 │
          ┌──────────────────────▼──────────────────────────┐
          │              HYPERVISEUR PHYSIQUE                │
          │           [hostname]  —  [IP Management]         │
          │                                                  │
          │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
          │  │ vps-web  │  │  vps-db  │  │vps-proxy │       │
          │  │10.10.0.10│  │10.10.0.11│  │10.10.0.12│       │
          │  └──────────┘  └──────────┘  └──────────┘       │
          │                                                  │
          │  ┌──────────┐  ┌──────────┐                      │
          │  │ vps-mon  │  │vps-backup│                      │
          │  │10.10.0.13│  │10.10.0.14│                      │
          │  └──────────┘  └──────────┘                      │
          └──────────────────────────────────────────────────┘
```
 
---
 
## Hyperviseur
 
| Propriété | Valeur |
|---|---|
| **Hostname** | `[nom-hyperviseur]` |
| **Constructeur / Modèle** | [Dell / HPE / Supermicro / ...] |
| **CPU** | [ex. Intel Xeon E5-2690 v4 – 14 cores] |
| **RAM** | [ex. 128 GB DDR4 ECC] |
| **Stockage** | [ex. 2× 1 TB SSD NVMe RAID-1 + 4× 4 TB HDD RAID-10] |
| **Réseau** | [ex. 2× 10 GbE Intel X550] |
| **Alimentation** | [ex. 2× 750 W redondantes] |
| **Localisation** | [Datacenter, Rack, Unité] |
| **Hyperviseur** | Proxmox VE `8.x` — [URL: https://[ip]:8006] |
| **Accès** | HTTPS + 2FA / VPN requis |
 
---
 
## Inventaire des VPS
 
| ID | Hostname | Rôle | vCPU | RAM | Disque | IP | OS | Statut |
|---|---|---|---|---|---|---|---|---|
| 100 | `vps-web-01` | Serveur Web | 2 | 4 GB | 40 GB | `10.10.0.10` | Ubuntu 22.04 | 🟢 actif |
| 101 | `vps-db-01` | Base de données | 4 | 8 GB | 100 GB | `10.10.0.11` | Debian 12 | 🟢 actif |
| 102 | `vps-proxy-01` | Reverse Proxy | 1 | 2 GB | 20 GB | `10.10.0.12` | Ubuntu 22.04 | 🟢 actif |
| 103 | `vps-monitoring` | Supervision | 2 | 4 GB | 50 GB | `10.10.0.13` | Ubuntu 22.04 | 🟢 actif |
| 104 | `vps-backup` | Sauvegarde | 1 | 2 GB | 500 GB | `10.10.0.14` | Debian 12 | 🟢 actif |
 
---
 
## Détail des VPS
 
<details>
<summary><strong>VM 100 — vps-web-01</strong> · Serveur Web / Frontend</summary>
### Caractéristiques
 
| | |
|---|---|
| **OS** | Ubuntu 22.04 LTS |
| **IP** | `10.10.0.10` |
| **vCPU / RAM** | 2 / 4 GB |
| **Disque** | 40 GB SSD |
| **Passerelle** | `10.10.0.1` |
| **DNS** | `1.1.1.1`, `8.8.8.8` |
 
### Services
 
- **Nginx 1.24** — Reverse proxy & fichiers statiques
- **PHP-FPM 8.2** — Exécution PHP
- **Certbot (Let's Encrypt)** — Certificats TLS (renouvellement auto)
- **UFW** — Pare-feu local (ports 80, 443, 22)
### Accès
 
```bash
ssh admin@10.10.0.10 -p [port] -i ~/.ssh/id_rsa_infra
```
 
### Notes
 
> Point d'entrée HTTP/HTTPS pour toutes les applications. Logs dans `/var/log/nginx/`.
 
</details>
---
 
<details>
<summary><strong>VM 101 — vps-db-01</strong> · Serveur Base de Données</summary>
### Caractéristiques
 
| | |
|---|---|
| **OS** | Debian 12 (Bookworm) |
| **IP** | `10.10.0.11` |
| **vCPU / RAM** | 4 / 8 GB |
| **Disque** | 100 GB SSD |
| **Passerelle** | `10.10.0.1` |
| **DNS** | `1.1.1.1`, `8.8.8.8` |
 
### Services
 
- **PostgreSQL 16** — Base de données principale
- **Redis 7** — Cache en mémoire & broker de messages
- **pgBackRest** — Sauvegardes incrémentales WAL
- **Fail2ban** — Protection brute-force
### Accès
 
```bash
ssh admin@10.10.0.11 -p [port] -i ~/.ssh/id_rsa_infra
# Accès DB uniquement depuis 10.10.0.10 (vps-web-01)
```
 
### Notes
 
> Aucune exposition publique. Sauvegardes WAL en continu vers `vps-backup`. Credentials dans le coffre-fort.
 
</details>
---
 
<details>
<summary><strong>VM 102 — vps-proxy-01</strong> · Reverse Proxy / Load Balancer</summary>
### Caractéristiques
 
| | |
|---|---|
| **OS** | Ubuntu 22.04 LTS |
| **IP** | `10.10.0.12` |
| **vCPU / RAM** | 1 / 2 GB |
| **Disque** | 20 GB SSD |
 
### Services
 
- **HAProxy 2.8** — Répartition de charge & terminaison SSL
- **Keepalived** — Haute disponibilité (VIP)
- **Logrotate** — Rotation des journaux
### Notes
 
> Première ligne de défense. Achemine le trafic vers les VPS selon les règles ACL.
 
</details>
---
 
<details>
<summary><strong>VM 103 — vps-monitoring</strong> · Supervision & Alertes</summary>
### Caractéristiques
 
| | |
|---|---|
| **OS** | Ubuntu 22.04 LTS |
| **IP** | `10.10.0.13` |
| **vCPU / RAM** | 2 / 4 GB |
| **Disque** | 50 GB SSD |
 
### Services
 
- **Prometheus 2.x** — Collecte des métriques
- **Grafana 10** — Tableaux de bord (`http://10.10.0.13:3000`)
- **Alertmanager** — Alertes Email / Slack / PagerDuty
- **Node Exporter** — Métriques système sur chaque VPS
- **Loki** — Agrégation des logs
### Notes
 
> Alertes configurées : CPU > 85 %, RAM > 90 %, disque > 80 %, perte de service.
 
</details>
---
 
<details>
<summary><strong>VM 104 — vps-backup</strong> · Sauvegarde</summary>
### Caractéristiques
 
| | |
|---|---|
| **OS** | Debian 12 (Bookworm) |
| **IP** | `10.10.0.14` |
| **vCPU / RAM** | 1 / 2 GB |
| **Disque** | 500 GB SSD |
 
### Services
 
- **Proxmox Backup Server** — Sauvegardes des VMs
- **rsync** — Synchronisation des données applicatives
- **rclone** — Réplication offsite (S3 / B2)
### Notes
 
> Destination centrale pour toutes les sauvegardes. Rétention : 7j / 4s / 3m. Test de restauration trimestriel.
 
</details>
---
 
## Réseau
 
### Plan d'adressage
 
| Interface | VLAN | Sous-réseau | Rôle |
|---|---|---|---|
| `vmbr0` | — | `192.168.1.0/24` | LAN Management |
| `vmbr1` | 100 | `10.10.0.0/24` | VMs Production |
| `vmbr2` | 200 | `10.20.0.0/24` | VMs Staging |
| WAN | — | `[IP Publique]` | Accès Internet |
 
### Ports ouverts
 
| VPS | Port | Protocole | Source | Service |
|---|---|---|---|---|
| `vps-proxy-01` | 80 | TCP | 0.0.0.0/0 | HTTP |
| `vps-proxy-01` | 443 | TCP | 0.0.0.0/0 | HTTPS |
| tous | 22 | TCP | 10.10.0.0/24 | SSH (LAN only) |
| `vps-db-01` | 5432 | TCP | 10.10.0.10 | PostgreSQL |
| `vps-monitoring` | 3000 | TCP | 10.10.0.0/24 | Grafana |
 
---
 
## Sécurité
 
- **Authentification SSH** : clés uniquement, mot de passe désactivé
- **Root SSH** : désactivé sur tous les VPS — utiliser `sudo`
- **Fail2ban** : actif partout (seuil : 5 tentatives / 10 min)
- **VPN** : obligatoire pour accéder aux VPS internes
- **Secrets** : [Bitwarden / Vault / KeePass] — rotation trimestrielle
- **TLS** : Let's Encrypt, renouvellement automatique via Certbot
- **Mises à jour sécurité** : automatiques (`unattended-upgrades`)
---
 
## ⚙️ Procédures
 
### Démarrer / Arrêter un VPS
 
```bash
# Proxmox CLI
qm start <vmid>
qm shutdown <vmid>
qm status <vmid>
 
# Ou via l'interface web : https://[hyperviseur]:8006
```
 
### Créer un nouveau VPS
 
```bash
# 1. Choisir un ID libre dans la plage 100–999
# 2. Sélectionner le template OS depuis le stockage NAS
# 3. Configurer vCPU / RAM / disque / VLAN
# 4. Attribuer une IP fixe (voir plan réseau)
# 5. Lancer le playbook Ansible d'initialisation
ansible-playbook playbooks/init-vps.yml -e "vmid=<id> hostname=<name>"
# 6. Mettre à jour ce README + ajouter au monitoring
```
 
### Restaurer un VPS
 
```bash
# Via Proxmox Backup Server
proxmox-backup-client restore <datastore> <snapshot> /dev/[disk]
# Vérifier : services, données, connectivité réseau
# Documenter l'incident dans le journal ci-dessous
```
 
---
 
## Supervision
 
| Métrique | Avertissement | Critique |
|---|---|---|
| CPU | > 75 % | > 90 % |
| RAM | > 80 % | > 95 % |
| Disque | > 75 % | > 90 % |
| Charge (load avg) | > 2× nb CPU | > 4× nb CPU |
| Latence réseau | > 100 ms | timeout |
 
**Grafana** : `http://10.10.0.13:3000` *(accès VPN requis)*
 
---
 
## Contacts
 
| Rôle | Nom | Contact | Délai |
|---|---|---|---|
| N1 – Surveillance | [Nom] | [email / tél] | 15 min |
| N2 – Admin Sys | [Nom] | [email / tél] | 1 h |
| N3 – Architecte | [Nom] | [email / tél] | 4 h |
 
---
 
## Journal des Modifications
 
| Version | Date | Auteur | Description |
|---|---|---|---|
| 1.0 | Mai 2026 | [Votre nom] | Création initiale |
 
---
 
<div align="center">
*Confidentiel — Usage interne uniquement*
 
</div>