# TP 21 - Architecture Micro-services avec WebClient

Ce projet implémente une architecture micro-services complète utilisant Spring Boot, Spring Cloud Netflix Eureka, et WebClient pour la communication inter-services.

## 🏗️ Architecture

Le projet est composé de 3 modules principaux :

| Module | Port | Description |
|--------|------|-------------|
| **eureka-server** | `8761` | Serveur de découverte de services (Service Discovery) |
| **service-client** | `8081` | Micro-service de gestion des clients (Persistance MySQL) |
| **service-car** | `8082` | Micro-service de gestion des voitures (Communication via WebClient) |

### Diagramme de Communication

```mermaid
graph TB
    subgraph Infrastructure
        ES[Eureka Server :8761]
    end
    
    subgraph Services
        SC[service-client :8081]
        CAR[service-car :8082]
    end
    
    subgraph Données
        DB1[(MySQL: clientservicedb)]
        DB2[(MySQL: carservicedb)]
    end
    
    SC -->|S'enregistre| ES
    CAR -->|S'enregistre| ES
    CAR -->|Appel HTTP (WebClient)| SC
    SC --> DB1
    CAR --> DB2
```

## 🛠️ Prérequis

- **Java JDK 17** ou supérieur
- **Maven**
- **MySQL** (exécuté localement sur le port 3306)
- **Postman** ou **cURL** pour tester les APIs

## 🚀 Installation et Lancement

### 1. Configuration de la Base de Données
Assurez-vous que votre serveur MySQL est démarré. Les services sont configurés pour utiliser l'utilisateur `root` sans mot de passe (ou avec mot de passe vide).
*Les bases de données `clientservicedb` et `carservicedb` seront créées automatiquement.*

> Si vous avez un mot de passe MySQL, modifiez le fichier `application.yml` dans `service-client` et `service-car`.

### 2. Démarrage des Services
Il est **impératif** de démarrer les services dans l'ordre suivant :

#### Terminal 1 : Eureka Server
```bash
cd eureka-server
mvn spring-boot:run
```
> Attendez que le serveur démarre (~30s). Vérifiez le dashboard : http://localhost:8761

#### Terminal 2 : Service Client
```bash
cd service-client
mvn spring-boot:run
```

#### Terminal 3 : Service Car
```bash
cd service-car
mvn spring-boot:run
```

---

## 🧪 Tests et Utilisation

### Étape 1 : Créer un Client (via service-client)
**POST** `http://localhost:8081/api/clients`
```json
{
  "nom": "Salma",
  "age": 22
}
```

### Étape 2 : Créer une Voiture (via service-car)
**POST** `http://localhost:8082/api/cars`
```json
{
  "marque": "Toyota",
  "modele": "Yaris",
  "clientId": 1
}
```

### Étape 3 : Récupérer les Voitures avec Données Client (Enrichissement)
Ce service va chercher la voiture en base locale, puis appelle `service-client` pour récupérer les détails du client associé.

**GET** `http://localhost:8082/api/cars`

**Réponse attendue :**
```json
[
  {
    "id": 1,
    "marque": "Toyota",
    "modele": "Yaris",
    "clientId": 1,
    "client": {
      "id": 1,
      "nom": "Salma",
      "age": 22.0
    }
  }
]
```

## Capture d'ecran

![alt text](image.png)