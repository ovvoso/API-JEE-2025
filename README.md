# API DITI4 JEE 2025 - Gestion des Personnes et Patients

## Description
API REST développée en Java EE pour la gestion des personnes et des patients. Cette application utilise JPA/Hibernate pour la persistance des données avec PostgreSQL comme base de données.

## Technologies utilisées
- **Java 17**
- **Java EE / Jakarta EE**
- **JAX-RS** (Jersey) - pour les services REST
- **JPA / Hibernate** - pour la persistance des données
- **PostgreSQL** - base de données
- **Maven** - gestion des dépendances
- **Lombok** - réduction du code boilerplate
- **CDI (Contexts and Dependency Injection)**

## Structure du projet
```
src/
├── main/
│   ├── java/
│   │   └── sn/isi/diti/
│   │       ├── Model/
│   │       │   ├── Personne.java
│   │       │   └── Patient.java
│   │       ├── Repository/
│   │       │   ├── PersonneRepository.java
│   │       │   └── PatientRepository.java
│   │       ├── rest/
│   │       │   ├── ApplicationConfig.java
│   │       │   ├── PersonneRest.java
│   │       │   └── PatientRest.java
│   │       └── JPAUtil.java
│   └── resources/
│       └── META-INF/
│           ├── persistence.xml
│           └── beans.xml
```

## Prérequis
- **JDK 17** ou supérieur
- **PostgreSQL** 12+
- **Maven** 3.6+
- **Serveur d'application** compatible Java EE (Tomcat, WildFly, etc.)

## Configuration de la base de données

### 1. Installation de PostgreSQL
Installez PostgreSQL et créez une base de données :
```sql
CREATE DATABASE gestion_diti4;
```

### 2. Configuration de la connexion
Copiez le fichier template et configurez votre connexion :
```bash
# Copiez le fichier template
cp src/main/resources/META-INF/persistence.xml.template src/main/resources/META-INF/persistence.xml
```

Puis modifiez `src/main/resources/META-INF/persistence.xml` avec vos paramètres :
- **URL** : `jdbc:postgresql://localhost:5432/gestion_diti4`
- **Utilisateur** : `votre_utilisateur`
- **Mot de passe** : `votre_mot_de_passe`

## Installation et démarrage

### 1. Cloner le projet
```bash
git clone <url-du-repo>
cd api_diti4_jee_2025_2
```

### 2. Compiler le projet
```bash
mvn clean compile
```

### 3. Packager l'application
```bash
mvn clean package
```

### 4. Déployer
Déployez le fichier WAR généré (`target/api_diti4_jee_2025_2-1.0-SNAPSHOT.war`) sur votre serveur d'application.

## API Endpoints

### Base URL
```
http://localhost:8080/api_diti4_jee_2025_2/api
```

## Fonctionnalités implémentées
- ✅ CRUD complet pour les entités Personne et Patient
- ✅ Persistance avec JPA/Hibernate
- ✅ API REST avec JAX-RS
- ✅ Configuration CDI
- ✅ Gestion automatique des transactions
- ✅ Validation des données avec Lombok

## Tests

### Test avec curl
```bash
# Récupérer toutes les personnes
curl -X GET http://localhost:8080/api_diti4_jee_2025_2/api/personnes

# Ajouter une personne
curl -X POST http://localhost:8080/api_diti4_jee_2025_2/api/personnes \
  -H "Content-Type: application/json" \
  -d '{"nom":"Test","prenom":"User","age":25}'
```

## Contribution
1. Fork le projet
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/nouvelle-fonctionnalite`)
3. Committez vos changements (`git commit -am 'Ajout d'une nouvelle fonctionnalité'`)
4. Poussez vers la branche (`git push origin feature/nouvelle-fonctionnalite`)
5. Créez une Pull Request

## Licence
Ce projet est sous licence MIT.

## 👨‍💻 Auteur

**Thierno Maadjou Sow**

- 📧 Email: thiernomaadjous@gmail.com
- 💼 LinkedIn: [Thierno Maadjou Sow](www.linkedin.com/in/sow-thierno-maadjou-developpeur)
- 🌐 GitHub: [ThiernoMaadjou](https://github.com/ThiernoMaadjou)

## 📞 Contact

Pour toute question ou suggestion concernant ce projet, n'hésitez pas à me contacter!

---

⭐ Si ce projet vous a été utile, n'hésitez pas à lui mettre une étoile sur GitHub!
