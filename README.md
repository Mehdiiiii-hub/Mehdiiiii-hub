# Mehdi Guellaf

Étudiant en 3e année du Bachelor Cybersécurité de l'ESILV (Paris La Défense).\
**Je cherche un stage de 6 mois en cybersécurité à partir de mai 2027, en Île-de-France : SOC, détection, pentest ou GRC.**

Je travaille des deux côtés, attaque et défense : on détecte mieux ce qu'on sait reproduire.

## Ce que j'ai construit

| Projet | Ce qu'il montre | Stack |
| --- | --- | --- |
| [soc-lab](https://github.com/Mehdiiiii-hub/soc-lab) : supervision et détection (stage, distributeur automobile) | 271 alertes Wazuh en 24 h de tests, techniques classées MITRE ATT&CK ; panne d'agent détectée en 3 min | pfSense, Zabbix 7.0, Wazuh 4.9 |
| [CyberSOC AI](https://github.com/Mehdiiiii-hub/cybersoc-ai) : la défense | Assistant SOC local : tri de logs, score de menace, corrélation des attaques par IP, mapping MITRE ATT&CK, questions à un LLM appuyé sur une base de connaissances | Python, Ollama, ChromaDB |
| [BotRadar](https://github.com/Mehdiiiii-hub/botradar) : la détection | Trouve les robots dans un journal web, preuves à l'appui : rythme, empreinte TLS (JA4), adresses multiples. Sur un vrai journal, à l'aveugle : 79 % des robots déclarés retrouvés dès 5 pages, 147 tests | Python |
| [AI Recon Assistant](https://github.com/Mehdiiiii-hub/ai-recon-assistant) : l'attaque, en lab | Scan nmap limité à un périmètre autorisé, 19 règles CVE / ATT&CK, rapport de pentest dont chaque identifiant cité par l'IA est vérifié | Python, Nmap, Ollama |
| [RugRadar](https://github.com/Mehdiiiii-hub/rugradar) : l'enquête | Détection d'arnaques sur la blockchain Solana : 26 pièges documentés, origine des fonds, [étude de cas sur deux tokens réels](https://github.com/Mehdiiiii-hub/rugradar/blob/main/docs/case-study/README.md), 223 tests | Python, React, Ollama |
| [AI Log Analyzer](https://github.com/Mehdiiiii-hub/ai-log-analyzer) | Détection par règles sur logs Linux et Windows : brute-force, password spraying, connexion réussie après échecs (T1110, T1078), 52 tests | Python |
| [Veritas](https://github.com/Mehdiiiii-hub/veritas) | Anti-cheat PC check pour serveurs FiveM : traces forensiques Windows (Prefetch, BAM, Amcache, USN, mémoire), panel staff, sessions signées HMAC | C#, .NET, Python, FastAPI |

Dans les trois projets avec IA, la règle est la même : **le code trouve, l'IA explique seulement**.

### Projets de cours

| Projet | Ce qu'il montre | Stack |
| --- | --- | --- |
| Serveur C2 (ethical hacking, avec Thomas François) | Communication multi-clients, persistance Windows et Linux, en environnement de test | Python, sockets |
| Pentest web en black box | Énumération, contournement d'authentification, manipulation de sessions ; 5 vulnérabilités cotées CVSS | Burp Suite, Gobuster |
| Déploiement sécurisé Docker / Kubernetes | Isolation réseau, gestion des secrets, scan d'images | Kubernetes, NetworkPolicy, Trivy, HAProxy |

## Outils

**Détection et supervision** : Wazuh, Zabbix, pfSense, Wireshark, MITRE ATT&CK\
**Offensif** : Nmap, Metasploit, Burp Suite, Hydra, Gobuster, Ghidra\
**Gouvernance** : analyse de risques, ISO 27001\
**Systèmes** : Linux, Windows, Active Directory, Docker, Kubernetes\
**Code** : Python, Bash, C, C#

## Me contacter

- LinkedIn : [linkedin.com/in/mehdiguellaf](https://linkedin.com/in/mehdiguellaf)
- Email : mehdi.guellaf27@gmail.com
- TryHackMe : [tryhackme.com/p/mehdigh0667](https://tryhackme.com/p/mehdigh0667)
