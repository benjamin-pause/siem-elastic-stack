# siem-elastic-stack
# Déploiement d'une stack Elastic (SIEM) avec Fleet Server en HTTPS

Procédure réalisée dans le cadre d'un stage BTS SIO option SISR : mise en place d'une solution de supervision et de centralisation de logs basée sur Elastic Stack (Elasticsearch, Kibana, Fleet Server, Logstash, Beats), déployée via Docker Compose et sécurisée en HTTPS.

> Les noms de domaine, adresses IP et identifiants présents dans cette procédure ont été remplacés par des exemples génériques afin de respecter la confidentialité de l'infrastructure de l'entreprise d'accueil.

## Contexte et objectifs

L'entreprise souhaitait disposer d'une solution de type SIEM (Security Information and Event Management) pour centraliser les logs système, réseau et applicatifs, et superviser l'état de plusieurs machines (serveurs et postes clients) via des agents distants.

## Architecture mise en place

- **Elasticsearch** : moteur de stockage et d'indexation des logs
- **Kibana** : interface web de visualisation et d'administration
- **Fleet Server** : point d'entrée central pour gérer les agents Elastic à distance, sécurisé en HTTPS
- **Logstash** : pipeline d'ingestion de logs
- **Filebeat / Metricbeat / Auditbeat** : collecte respectivement des logs, des métriques système et des événements d'audit

Tous les services tournent dans des conteneurs Docker orchestrés par Docker Compose, sur un serveur Linux.

## Prérequis

- Serveur Linux avec Docker et Docker Compose installés
- Accès SSH avec droits root
- Un nom de domaine pointant vers le serveur (exemple utilisé ici : `siem.example.com`)
- Une plage de ports publics ouverte côté pare-feu/NAT

## 1. Génération du certificat auto-signé pour Fleet Server

```bash
mkdir -p /root/elasticsearch/certs
cd /root/elasticsearch/certs

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout fleet-server.key \
  -out fleet-server.crt \
  -subj "/CN=siem.example.com" \
  -addext "subjectAltName=DNS:siem.example.com,IP:10.0.0.10,IP:127.0.0.1"

chmod 644 /root/elasticsearch/certs/fleet-server.key
chmod 644 /root/elasticsearch/certs/fleet-server.crt
```

## 2. Génération des tokens de service Elasticsearch

```bash
# Token pour Kibana
curl -u elastic:VOTRE_MOT_DE_PASSE -X POST \
  "http://localhost:9200/_security/service/elastic/kibana/credential/token/kibana-token"

# Token pour Fleet Server
curl -u elastic:VOTRE_MOT_DE_PASSE -X POST \
  "http://localhost:9200/_security/service/elastic/fleet-server/credential/token/fleet-token"
```

Les tokens générés sont ensuite injectés dans le fichier `docker-compose.yml` (ou idéalement dans un fichier `.env` non versionné).

## 3. Fichier docker-compose.yml (extrait simplifié)

```yaml
version: '3.7'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.12.2
    environment:
      - discovery.type=single-node
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
      - xpack.security.enabled=true
    ports:
      - "9200:9200"
    volumes:
      - esdata:/usr/share/elasticsearch/data

  kibana:
    image: docker.elastic.co/kibana/kibana:8.12.2
    depends_on:
      - elasticsearch
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - ELASTICSEARCH_SERVICEACCOUNTTOKEN=${KIBANA_TOKEN}
    ports:
      - "5601:5601"

  fleet-server:
    image: docker.elastic.co/beats/elastic-agent:8.12.2
    depends_on:
      - elasticsearch
      - kibana
    environment:
      - FLEET_SERVER_ENABLE=true
      - FLEET_SERVER_ELASTICSEARCH_HOST=http://elasticsearch:9200
      - FLEET_SERVER_SERVICE_TOKEN=${FLEET_TOKEN}
      - FLEET_SERVER_CERT=/certs/fleet-server.crt
      - FLEET_SERVER_CERT_KEY=/certs/fleet-server.key
      - FLEET_URL=https://siem.example.com:8220
    volumes:
      - ./certs:/certs
    ports:
      - "8220:8220"

volumes:
  esdata:
```

> Le fichier complet inclut également Logstash, Filebeat, Metricbeat et Auditbeat pour la collecte de logs, métriques et événements d'audit.

## 4. Démarrage de la stack

```bash
cd /root/elasticsearch
docker compose up -d

docker ps
docker logs elasticsearch --tail 10
docker logs kibana --tail 10
docker logs fleet-server --tail 10
```

## 5. Configuration de Fleet dans Kibana

1. Se connecter à Kibana (`https://siem.example.com:5601`)
2. Aller dans **Fleet → Settings**
3. Ajouter l'URL du Fleet Server : `https://siem.example.com:8220`
4. Enregistrer

## 6. Vérification du Fleet Server

```bash
curl -k https://siem.example.com:8220/api/status
```

Réponse attendue : statut `DEGRADED` au démarrage, puis `HEALTHY` une fois la stack stabilisée.

## 7. Enrôlement d'un agent Elastic

Le token d'enrollment se récupère dans **Kibana → Fleet → Enrollment tokens**, pour la policy concernée.

**macOS (Apple Silicon)**
```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-8.12.2-darwin-aarch64.tar.gz
tar xzvf elastic-agent-8.12.2-darwin-aarch64.tar.gz
cd elastic-agent-8.12.2-darwin-aarch64

sudo ./elastic-agent install \
  --url=https://siem.example.com:8220 \
  --enrollment-token=VOTRE_TOKEN \
  --insecure
```

**Windows (PowerShell, en administrateur)**
```powershell
Invoke-WebRequest -Uri "https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-8.12.2-windows-x86_64.zip" -OutFile "elastic-agent.zip"
Expand-Archive -Path "elastic-agent.zip" -DestinationPath "C:\elastic-agent"
cd C:\elastic-agent\elastic-agent-8.12.2-windows-x86_64

.\elastic-agent.exe install `
  --url=https://siem.example.com:8220 `
  --enrollment-token=VOTRE_TOKEN `
  --insecure
```

**Linux**
```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-8.12.2-linux-x86_64.tar.gz
tar xzvf elastic-agent-8.12.2-linux-x86_64.tar.gz
cd elastic-agent-8.12.2-linux-x86_64

sudo ./elastic-agent install \
  --url=https://siem.example.com:8220 \
  --enrollment-token=VOTRE_TOKEN \
  --insecure
```

## Tableau récapitulatif des ports

| Service | Port interne | Rôle |
|---|---|---|
| Elasticsearch | 9200 | API REST |
| Kibana | 5601 | Interface web |
| Fleet Server | 8220 | Gestion des agents (HTTPS) |
| Logstash | 5044 | Ingestion de logs |

## Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Fleet ne s'initialise pas | Bug connu sur une version antérieure d'Elastic | Mise à jour vers la version 8.12.2 |
| Token Kibana invalide | Changement de version du service | Régénération via l'API de tokens de service |
| Token Fleet invalide | Changement de version du service | Régénération via l'API de tokens de service |
| Permission denied sur le certificat | Droits trop restrictifs sur les fichiers | `chmod 644` sur les fichiers `.crt` et `.key` |
| L'enrôlement de l'agent échoue | Port Fleet Server non exposé publiquement | Vérification des règles de pare-feu / NAT |

## Compétences mobilisées

- Conteneurisation avec Docker et Docker Compose
- Sécurisation des flux avec certificats TLS (génération, configuration)
- Administration d'une stack Elastic (Elasticsearch, Kibana, Fleet Server, Logstash, Beats)
- Gestion des tokens d'authentification de services
- Diagnostic et résolution d'incidents (logs, statuts d'API, permissions)
- Déploiement d'agents multi-plateformes (Windows, macOS, Linux)
