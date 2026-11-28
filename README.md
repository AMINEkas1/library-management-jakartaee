# 📚 Gestion de Bibliothèque — Système Web d'Emprunt de Livres

![Java](https://img.shields.io/badge/Java_17+-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Jakarta_EE-007396?style=flat&logo=java&logoColor=white)
![JSP / JSTL](https://img.shields.io/badge/JSP_%2F_JSTL-5382A1?style=flat)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC_%2F_PRG-5C6BC0?style=flat)

Application web d'emprunt et de gestion de catalogue de livres développée en **Jakarta EE** (Servlets, JSP/JSTL, JavaBeans) selon l'architecture **MVC** et le pattern **Post-Redirect-Get (PRG)**.  
*Projet réalisé en binôme dans le cadre du cycle d'ingénieur informatique à **Polytech Tours**.*

> **Note :** Ce dépôt a été transféré depuis le dépôt universitaire de Polytech Tours à des fins de présentation portfolio.

---

## ✨ Fonctionnalités Principales

- **Consultation du Catalogue :** Affichage dynamique des ouvrages disponibles et du nombre d'exemplaires en stock.
- **Emprunt & Retour de Livres :** Gestion complète du cycle d'emprunt par utilisateur avec mise à jour immédiate des disponibilités.
- **Gestion des Contextes Mémoire :**
  - **`ServletContext` :** Partage de l'état global du catalogue et des emprunts à l'échelle de l'application.
  - **`HttpSession` :** Suivi personnalisé de la session et des emprunts en cours pour chaque lecteur.
- **Sécurisation des Formulaires (Pattern PRG) :** Implémentation systématique du cycle **Post-Redirect-Get** afin d'éviter la double soumission de formulaires lors du rafraîchissement de page.

---

## 🛠️ Stack Technique & Architecture

- **Backend :** Java 17+, Jakarta EE (`jakarta.servlet`), Servlets, Listeners.
- **Frontend :** JSP (JavaServer Pages), JSTL (Jakarta Standard Tag Library), HTML5 / CSS3.
- **Architecture :** Modèle-Vue-Contrôleur (**MVC**) avec séparation stricte entre les **JavaBeans** (modèle), les **Servlets** (contrôleurs) et les vues **JSP** (placées sous `WEB-INF` pour empêcher tout accès direct).
- **Qualité & Build :** Apache Maven, **JUnit 5** (suite de 13 tests unitaires couvrant la logique métier).
- **Serveur d'applications :** Apache Tomcat 10+ / Eclipse GlassFish.

```text
library-management-jakartaee/
├── src/
│   ├── main/
│   │   ├── java/.../
│   │   │   ├── model/           # JavaBeans (Book, User, Loan, Library)
│   │   │   ├── controller/      # Servlets MVC & gestion du cycle PRG
│   │   │   └── listener/        # Initialisation du ServletContext au démarrage
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       │   ├── views/       # Pages JSP / JSTL sécurisées
│   │       │   └── web.xml      # Descripteur de déploiement Jakarta EE
│   │       └── assets/          # Feuilles de style CSS
│   └── test/
│       └── java/.../            # Suite de 13 tests unitaires (JUnit 5)
└── pom.xml                      # Dépendances Jakarta EE & configuration Maven
```

---

## 👨‍💻 Contributions Principales (Amine KASSEMI)

- Conception des **modèles de données (JavaBeans)** et de la logique métier d'emprunt/restitution en mémoire.
- Implémentation des **Servlets contrôleurs** et mise en place du pattern **PRG (Post-Redirect-Get)** pour fiabiliser la navigation.
- Conception et exécution d'une suite de **13 tests unitaires sous JUnit 5** validant les règles de gestion et les cas limites.

---

## 🚀 Installation & Démarrage Rapide

### Prérequis
- **Java JDK 17+**
- **Apache Maven 3.8+**
- **Apache Tomcat 10.1+** (compatible avec l'espace de noms `jakarta.servlet.*`)

### Compilation & Déploiement
1. Cloner le dépôt et générer l'archive `.war` via Maven :
   ```bash
   git clone [https://github.com/AMINEkas1/library-management-jakartaee.git](https://github.com/AMINEkas1/library-management-jakartaee.git)
   cd library-management-jakartaee
   mvn clean package
   ```
2. Déployer le fichier généré `target/*.war` dans le dossier `webapps/` de votre serveur **Apache Tomcat** (ou lancer directement le serveur configuré depuis **IntelliJ IDEA** / **Eclipse**).
3. Accéder à l'application depuis votre navigateur sur `http://localhost:8080/libraryProject/`.

---

## 🧪 Exécution des Tests Unitaires

```bash
mvn test
```
*Exécute les 13 tests unitaires JUnit 5 validant la gestion du catalogue, des emprunts et des sessions.*
