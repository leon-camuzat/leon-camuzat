### 👋 Léon Camuzat – Alternant cybersécurité · SOC & accès à privilèges

Alternant à la **DSI de la Ville de Marseille** (équipe Cyber) · Licence Administrateur d'Infrastructures Sécurisées (RNCP 6) à [La Plateforme](https://laplateforme.io), Master Expert Sécurité du SI dès 2027.

📄 [CV](https://github.com/leon-camuzat/CV) · 🌐 [Portfolio](https://leon-camuzat.github.io/mon_portfolio) · 💼 [LinkedIn](https://www.linkedin.com/in/leon-camuzat) · ✉️ [Email](mailto:leon.camuzat@laplateforme.io)

---
### 💼 Expérience
**Alternant Sécurité du SI** – DSI Ville de Marseille, équipe Cyber *(sept. 2025 – août 2027)*
- **SOC & EDR** : qualification et investigation des alertes, administration de la console EDR, intervention sur les postes compromis, rapport quotidien à l'équipe sécurité
- **Bastion d'accès de secours** : conception d'une solution open source (Apache Guacamole) pour les serveurs de la DSI et les prestataires, à l'échelle d'un SI de ~10 000 agents, présentée au RSSI
- **Sécurité opérationnelle** : poste de contrôle des supports USB, certificats de signature électronique, mallette de tests d'intrusion physique, support N1 (ITSM)

---
### ⭐ Projets phares
| Projet | Ce qu'il démontre | Outils |
|---|---|---|
| 🔐 [**Bastion Guacamole**](https://github.com/leon-camuzat/Bastion) | Accès RDP/SSH/VNC centralisé via navigateur, isolation réseau. *Base du bastion déployé à la DSI.* | Guacamole, Nginx, Debian |
| 🛡️ [**Plateforme SOC**](https://github.com/leon-camuzat/Plateforme_SOC) | Chaîne complète supervision → détection → réponse à incident | Zabbix, Grafana, ELK, TheHive, MISP |
| 🐺 [**Wazuh EDR**](https://github.com/leon-camuzat/Wazuh_EDR) | Règles de détection mappées MITRE ATT&CK, blocage automatique de l'attaquant en 10 s | Wazuh, Elastic, Kali |
| 🕵️ [**Analyse Forensic**](https://github.com/leon-camuzat/Analyse_Forensic) | Investigation d'un poste compromis : victime, RAT, serveur C2, IOC | Wireshark, MITRE ATT&CK |
| 🎯 [**Nessus & Metasploit**](https://github.com/leon-camuzat/Nessus) | Scan de vulnérabilités, exploitation jusqu'à root, remédiation | Nessus, Metasploit, Kali |

---
### 🛠️ Compétences
**Identité & accès**
![Apache Guacamole](https://img.shields.io/badge/Apache_Guacamole-578B34?style=flat&logo=apache&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat&logo=windows&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=flat&logo=microsoft&logoColor=white)
![OpenLDAP](https://img.shields.io/badge/OpenLDAP-000000?style=flat&logo=openldap&logoColor=white)

**Détection & réponse**
![Wazuh](https://img.shields.io/badge/Wazuh-3D8FD1?style=flat&logoColor=white)
![ELK](https://img.shields.io/badge/ELK-005571?style=flat&logo=elastic&logoColor=white)
![TheHive](https://img.shields.io/badge/TheHive-F3D02F?style=flat&logoColor=black)
![MISP](https://img.shields.io/badge/MISP-2C3E50?style=flat&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)

**Systèmes & automatisation**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat&logo=windows&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

---
### 🎓 Formation & certifications
- **Master Expert Sécurité du SI (RNCP 7)** – La Plateforme *(2027-2029, alternance)*
- **Licence Administrateur d'Infrastructures Sécurisées (RNCP 6)** – La Plateforme *(2024-2027, alternance)*
- *Parcours antérieur : technicien son et lumière (IMFP, 2021) · BTS Audiovisuel (ESEC, 2017) · Bac S mention Bien*
- 🏅 **LPIC-1** *(en préparation)* · **MOOC CNIL – Atelier RGPD** · 🌍 Anglais B2 · Espagnol B1

---
### 📂 Tous les projets

<details>
<summary><b>3ème année</b> – Détection, vulnérabilités, conformité</summary>

**Détection & Réponse à incident**
- [**Plateforme SOC**](https://github.com/leon-camuzat/Plateforme_SOC) : monitoring temps réel (Zabbix, Prometheus, Grafana), analyse (Wireshark, ELK), traitement des incidents (TheHive, MISP), alerting automatisé et audit de l'infrastructure (Lynis, Docker Bench, Trivy).
- [**Wazuh EDR**](https://github.com/leon-camuzat/Wazuh_EDR) : Wazuh 4.14 en lab isolé, FIM, surveillance des processus et ports, règles personnalisées mappées MITRE (T1136), simulation d'attaque (nmap, hydra), réponse active iptables, intégration Elastic Stack (KQL).
- [**Analyse Forensic**](https://github.com/leon-camuzat/Analyse_Forensic) : méthodologie complète (collecte, hash SHA-256, analyse, reporting), identification de la victime (NBNS, Kerberos), détection d'un RAT Java et de son C2, IOC mappés MITRE ATT&CK.

**Gestion des vulnérabilités**
- [**Nessus**](https://github.com/leon-camuzat/Nessus) : scan CVSS (Metasploitable 2), exploitation Metasploit (Samba « usermap_script » → root, Meterpreter), remédiation et durcissement SSH.

**Conformité**
- [**Projet RGPD**](https://github.com/leon-camuzat/Projet---RGPD) : registre des traitements, AIPD/DPIA, simulation de violation de données, audit de conformité.

</details>

<details>
<summary><b>2ème année</b> – DevOps, systèmes, cloud</summary>

- [**GitHub Actions**](https://github.com/leon-camuzat/Github-Actions) : pipeline CI/CD sécurisé, secrets chiffrés, déploiement Ansible à moindre privilège.
- [**Terraform**](https://github.com/leon-camuzat/Terraform) : déploiement automatisé d'un lab cyber sur VMware.
- [**Ansible**](https://github.com/leon-camuzat/Ansible) : hardening de 3 serveurs Linux (SSH, UFW) via playbooks.
- [**Kubernetes**](https://github.com/leon-camuzat/Kubernetes) : cluster K3S 3 nœuds, RBAC, Secrets, Helm.
- [**Docker Swarm**](https://github.com/leon-camuzat/Docker_Swarm) : cluster de 7 VMs, supervision Prometheus/Grafana, tests PCA/PRA.
- [**Docker**](https://github.com/leon-camuzat/Docker) : images personnalisées via Dockerfile.
- [**Security Log Monitor**](https://github.com/leon-camuzat/PSMM) : collecte Python des échecs de connexion sur 3 serveurs, base MariaDB, rapports par mail.
- [**Holodeck**](https://github.com/leon-camuzat/Holodeck) : serveur multi-services (Nginx HTTPS, FTP TLS, DNS, LDAP).
- [**Azure AD**](https://github.com/leon-camuzat/Azure_AD) : Entra ID, MFA et accès conditionnel.
- [**AWS**](https://github.com/leon-camuzat/AWS_-_Azure) : IAM à moindre privilège, EC2, RDS, S3.

</details>

<details>
<summary><b>1ère année</b> – Infrastructures, Windows Server, réseau</summary>

- [**Bastion Guacamole**](https://github.com/leon-camuzat/Bastion) : RDP/SSH/VNC via navigateur, reverse proxy HTTPS, double interface.
- [**Mini Lab**](https://github.com/leon-camuzat/Mini_Lab) : NFS RAID5, DHCP/DNS/LDAP en failover, PAM-LDAP.
- [**VPN**](https://github.com/leon-camuzat/VPN) : OpenVPN, certificats easy-rsa.
- [**Wireshark**](https://github.com/leon-camuzat/Wire_Shark) : analyse de trames et de protocoles selon le modèle OSI.
- [**Windows Server – AD**](https://github.com/leon-camuzat/WIndows_Server_AD) : AD, OUs, GPOs, droits SMB/NTFS, import CSV.
- [**Windows Server – PXE**](https://github.com/leon-camuzat/Serveur-PXE) : déploiement WDS/WinPE.
- [**TrueNAS Scale**](https://github.com/leon-camuzat/TrueNAS-Scale) · [**NAS RAID5**](https://github.com/leon-camuzat/Serveur_NAS_RAID5) : stockage, partages et sauvegardes.
- [**LDAP**](https://github.com/leon-camuzat/LDAP) · [**VoIP**](https://github.com/leon-camuzat/Serveur_VOIP) · [**DHCP/DNS/SFTP**](https://github.com/leon-camuzat/ftp_dhcp_ssh) · [**Cisco Gateway**](https://github.com/leon-camuzat/Cisco_Gateway) · [**Cisco DHCP**](https://github.com/leon-camuzat/CISCO_DHCP_Serveur)
- [**Scripts**](https://github.com/leon-camuzat/Scripts) · [**Bash Shell**](https://github.com/leon-camuzat/Bash_Shell) · [**Dual-Boot**](https://github.com/leon-camuzat/Dual_Boot)
- [**Portfolio**](https://github.com/leon-camuzat/mon_portfolio) · [**Fan-site**](https://github.com/leon-camuzat/fan_site) · [**Morpion**](https://github.com/leon-camuzat/Morpion)

</details>

<details>
<summary><b>Projets personnels</b> – <a href="https://github.com/leon-camuzat/Station_de_Travail">Station de travail</a></summary>

- **Lab Bastion** : pare-feu, bastion, XRDP, AD, NAS, Web interne
- **Vaultwarden** auto-hébergé · **clé USB chiffrée** et sauvegardes automatisées
- **IA & n8n** : API Claude, pont local, anonymisation des données avant envoi (RGPD)
- **Dashboard Electron** centralisant projets, compétences et certifications

</details>
