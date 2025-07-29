# 🏥 API DITI4 JEE 2025 - Gestion des Personnes et Patients

## 📋 Description

API REST complète développée en **Java EE** pour la gestion efficace des personnes et des patients. Cette application API utilise les dernières technologies Java EE avec une architecture moderne basée sur les services REST, la persistance JPA/Hibernate et l'injection de dépendances CDI.

## 🚀 Technologies et Frameworks

### Backend
- **☕ Java 17**
- **🔷 Jakarta EE / Java EE** 
- **🌐 JAX-RS (Jersey 2.35)** 
- **🗄️ JPA / Hibernate 5.4.9**
- **🐘 PostgreSQL 42.7.4** 
- **📦 Maven**
- **🔧 Lombok 1.18.36** 
- **💉 CDI (Weld 6.0.0)**
- **🧪 JUnit 5.11.0** 

### Outils de Développement
- **📮 Postman** 
- **🎯 Jersey Jackson** 
- **🏗️ Apache Tomcat** 

## 🏗️ Architecture du Projet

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
│       ├── META-INF/
│       │   ├── persistence.xml         
│       │   ├── persistence.xml.template
│       │   └── beans.xml              
│       └── imag/                      
│           ├── api_img_personnes.png
│           ├── api_img_personnes_postman.png
│           ├── api_img_patients.png
│           └── api_img_patients_postman.png
```

## 🎯 Fonctionnalités

### ✅ API Personnes
- **GET** `/api/personnes` - Récupérer toutes les personnes
- **POST** `/api/personnes` - Créer une nouvelle personne
- **PUT** `/api/personnes` - Mettre à jour une personne
- **DELETE** `/api/personnes/{id}` - Supprimer une personne

### ✅ API Patients  
- **GET** `/api/patients` - Récupérer tous les patients
- **POST** `/api/patients` - Créer un nouveau patient
- **PUT** `/api/patients` - Mettre à jour un patient
- **DELETE** `/api/patients/{id}` - Supprimer un patient

## ⚡ Prérequis
- **JDK 17** ou supérieur
- **PostgreSQL** 12+
- **Maven** 3.6+
- **Serveur d'application** compatible Java EE (Tomcat, WildFly, etc.)



## 🌐 API Endpoints

### Base URL
```
http://localhost:8080/api_diti4_jee_2025_2/api
```

### Endpoints disponibles

#### **👥 Personnes**
| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/personnes` | Récupérer toutes les personnes |
| `POST` | `/personnes` | Créer une nouvelle personne |
| `PUT` | `/personnes` | Mettre à jour une personne |
| `DELETE` | `/personnes/{id}` | Supprimer une personne |

#### **🏥 Patients** 
| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/patients` | Récupérer tous les patients |
| `POST` | `/patients` | Créer un nouveau patient |
| `PUT` | `/patients` | Mettre à jour un patient |
| `DELETE` | `/patients/{id}` | Supprimer un patient |

### 📸 Captures d'écran des tests

#### **API Personnes**
![API Personnes - Interface](src/main/resources/imag/api_img_personnes.png)
*Interface de gestion des personnes*

![API Personnes - Tests Postman](src/main/resources/imag/api_img_personnes_postman.png)
*Tests Postman pour l'API Personnes*

#### **API Patients**
![API Patients - Interface](src/main/resources/imag/api_img_patients.png)
*Interface de gestion des patients*

![API Patients - Tests Postman](src/main/resources/imag/api_img_patients_postman.png)
*Tests Postman pour l'API Patients*

## 🔍 Exemples d'utilisation

### Test avec curl
```bash
# Récupérer toutes les personnes
curl -X GET http://localhost:8080/api_diti4_jee_2025_2/api/personnes

# Ajouter une personne
curl -X POST http://localhost:8080/api_diti4_jee_2025_2/api/personnes \
  -H "Content-Type: application/json" \
  -d '{"nom":"Test","prenom":"User","age":25}'

# Récupérer tous les patients
curl -X GET http://localhost:8080/api_diti4_jee_2025_2/api/patients

# Ajouter un patient
curl -X POST http://localhost:8080/api_diti4_jee_2025_2/api/patients \
  -H "Content-Type: application/json" \
  -d '{"nom":"Dupont","prenom":"Jean","age":45,"sexe":"M","telephone":"123456789","maladie":"Grippe"}'
```

### Test avec Postman
1. **Importez la collection** des endpoints dans Postman
2. **Configurez l'environnement** avec la base URL : `http://localhost:8080/api_diti4_jee_2025_2/api`
3. **Testez chaque endpoint** comme montré dans les captures d'écran

## 🏭 Architecture Technique

### **Modèle de données**
- **Personne** : Entité de base avec `id`, `nom`, `prenom`, `age`
- **Patient** : Extension avec `sexe`, `telephone`, `maladie`

### **Couches applicatives**
1. **Model** - Entités JPA avec annotations Lombok
2. **Repository** - Couche d'accès aux données avec JPA
3. **REST** - Contrôleurs JAX-RS pour l'exposition des services
4. **Configuration** - CDI et JPA setup

### **Sécurité**
- Configuration des données sensibles via template
- Exclusion des fichiers de configuration du versioning

## 🤝 Contribution
1. **Fork** le projet
2. **Créez une branche** pour votre fonctionnalité (`git checkout -b feature/nouvelle-fonctionnalite`)
3. **Committez** vos changements (`git commit -am 'Ajout d'une nouvelle fonctionnalité'`)
4. **Poussez** vers la branche (`git push origin feature/nouvelle-fonctionnalite`)
5. **Créez une Pull Request**

## 📄 Licence
Ce projet est sous licence **MIT**.

## 👨‍💻 Auteur

<div align="center">

### **Thierno Maadjou Sow**
*Développeur Java EE & Architecte API*

- 📧 Email: [thiernomaadjous@gmail.com]
- 💼 LinkedIn: [Thierno Maadjou Sow](https://www.linkedin.com/feed/?trk=hb_signin)
- 🌐 GitHub: [ThiernoMaadjou](https://github.com/ovvoso)

</div>

## 📞 Support & Contact

Pour toute question, suggestion ou support technique concernant ce projet, n'hésitez pas à :
- 📧 **M'envoyer un email** : thiernomaadjous@gmail.com
- 💼 **Me contacter sur LinkedIn** pour des discussions professionnelles
- 🐛 **Ouvrir une issue** sur GitHub pour les bugs ou améliorations

---

<div align="center">

### ⭐ Si ce projet vous a été utile, n'hésitez pas à lui mettre une étoile sur GitHub!

**🚀 API REST Java EE - Prête pour la production**

*Développé avec ❤️ par [Thierno Maadjou Sow](https://github.com/ThiernoMaadjou)*

</div>
