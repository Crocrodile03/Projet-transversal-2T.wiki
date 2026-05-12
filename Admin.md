# Infrastructure — [Nom du projet]
 
> Documentation technique de l'infrastructure. Dernière mise à jour : <!-- date -->
 
---
 
## Table des matières
 
- [Vue d'ensemble](#vue-densemble)
- [Serveurs](#serveurs)
- [Réseau & DNS](#réseau--dns)
- [Services](#services)
- [Sécurité](#sécurité)
- [Sauvegardes](#sauvegardes)
- [Monitoring](#monitoring)
- [Procédures](#procédures)
---
 
## Vue d'ensemble
 
```
Internet
    │
    ▼
[ Cloudflare / Reverse Proxy ]
    │
    ├──▶ [ VPS manager1 ] — Swarm Manager / NS / ...
    ├──▶ [ VPS worker1  ] — Worker
    └──▶ [ VPS worker2  ] — Worker
```
 
> Ajoute un schéma plus détaillé si besoin (draw.io, excalidraw, etc.)
 
---
 
## Serveurs
 
| Nom | Rôle | OS | IP publique | IP privée | Provider |
|-----|------|----|-------------|-----------|----------|
| manager1 | Swarm Manager, NS primaire | Debian 12 | `1.2.3.4` | `10.0.0.1` | OVH |
| worker1 | Swarm Worker | Debian 12 | `1.2.3.5` | `10.0.0.2` | OVH |
| worker2 | Swarm Worker | Debian 12 | `1.2.3.6` | `10.0.0.3` | OVH |
 
### Accès SSH
 
```bash
ssh debian@1.2.3.4    # manager1
ssh debian@1.2.3.5    # worker1
```
 
> 🔑 Les clés SSH sont dans le coffre-fort (Bitwarden / Vault / ...).
 
---
 
## Réseau & DNS
 
### Domaines
 
| Domaine | Registrar | NS | Expire |
|---------|-----------|-----|--------|
| monsite.com | OVH | ns1.monsite.com / ns2.monsite.com | 2026-01-01 |
 
### Enregistrements DNS principaux
 
| Record | Type | Valeur | TTL |
|--------|------|--------|-----|
| monsite.com | A | `1.2.3.4` | 3600 |
| www | A | `1.2.3.4` | 3600 |
| mail | A | `1.2.3.4` | 3600 |
| @ | MX | `mail.monsite.com` | 3600 |
 
### Firewall (UFW)
 
| Port | Proto | Accès | Service |
|------|-------|-------|---------|
| 22 | TCP | Restreint (IP fixe) | SSH |
| 53 | TCP/UDP | Public | BIND9 (DNS) |
| 80 | TCP | Public | HTTP |
| 443 | TCP | Public | HTTPS |
| 2377 | TCP | Privé | Docker Swarm |
 
---
 
## Services
 
### Docker / Docker Swarm
 
- **Mode** : Swarm (1 manager, N workers)
- **Compose files** : `./stacks/`
```bash
# Lister les services
docker service ls
 
# Déployer une stack
docker stack deploy -c stacks/monapp.yml monapp
```
 
### BIND9 (NS)
 
- **Config** : `/etc/bind/`
- **Zones** : `/etc/bind/zones/`
- **Relancer** : `sudo systemctl restart bind9`
### Nginx (Reverse Proxy)
 
- **Config** : `/etc/nginx/sites-available/`
- **Logs** : `/var/log/nginx/`
- **IP réelle** : `ngx_http_realip_module` activé
### Fail2ban
 
- **Jails actives** : `sshd`, `nginx-http-auth`
- **Vérifier les bans** : `sudo fail2ban-client status sshd`
---
 
## Sécurité
 
- [ ] Accès SSH par clé uniquement (password désactivé)
- [ ] Fail2ban actif sur SSH et Nginx
- [ ] UFW configuré sur tous les nœuds
- [ ] Certificats SSL via Let's Encrypt (Certbot)
- [ ] Mises à jour automatiques de sécurité (`unattended-upgrades`)
- [ ] Accès root désactivé
### Renouvellement SSL
 
```bash
sudo certbot renew --dry-run
```
 
---
 
## Sauvegardes
 
| Cible | Fréquence | Destination | Rétention |
|-------|-----------|-------------|-----------|
| `/etc` | Quotidien | S3 / Backblaze | 30 jours |
| Volumes Docker | Hebdo | S3 / Backblaze | 4 semaines |
| BDD | Quotidien | S3 / Backblaze | 7 jours |
 
```bash
# Script de backup manuel
./scripts/backup.sh
```
 
---
 
## Monitoring
 
| Outil | URL | Usage |
|-------|-----|-------|
| Uptime Kuma | https://status.monsite.com | Disponibilité services |
| Grafana | https://grafana.monsite.com | Métriques système |
| Netdata | http://10.0.0.1:19999 | Ressources temps réel |
 
---
 
## Procédures
 
### Ajouter un worker Swarm
 
```bash
# Sur le manager, récupérer le token
docker swarm join-token worker
 
# Sur le nouveau nœud
docker swarm join --token <TOKEN> 10.0.0.1:2377
```
 
### Ajouter une zone DNS
 
1. Créer `/etc/bind/zones/db.nouveaudomaine.com`
2. Ajouter la zone dans `/etc/bind/named.conf.local`
3. Incrémenter le serial
4. `sudo named-checkconf && sudo named-checkzone ... && sudo systemctl reload bind9`
### Débloquer une IP dans Fail2ban
 
```bash
sudo fail2ban-client set sshd unbanip <IP>
```
 
### Renouveler un certificat SSL manuellement
 
```bash
sudo certbot certonly --nginx -d monsite.com -d www.monsite.com
sudo systemctl reload nginx
```
 
---
 
## Changelog
 
| Date | Auteur | Changement |
|------|--------|------------|
| 2024-05-12 | @toi | Init documentation |
 
---
 
*Généré et maintenu manuellement — toute modification d'infra doit être reflétée ici.*