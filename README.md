#  Application "Recettes de Pizza" - README

##  Description du projet
Application Android développée en Java permettant de consulter une liste de recettes de pizzas avec leurs détails complets (ingrédients, étapes de préparation, durée, prix).

##  Architecture du projet

### Structure des packages
```
app/
├── src/main/
│   ├── java/com/example/pizzarecipes/
│   │   ├── classes/
│   │   │   └── Produit.java
│   │   ├── dao/
│   │   │   └── IDao.java
│   │   ├── service/
│   │   │   └── ProduitService.java
│   │   ├── adapter/
│   │   │   └── PizzaAdapter.java
│   │   └── ui/
│   │       ├── SplashActivity.java
│   │       ├── ListPizzaActivity.java
│   │       └── PizzaDetailActivity.java
│   └── res/
│       ├── layout/
│       │   ├── activity_splash.xml
│       │   ├── activity_list_pizza.xml
│       │   ├── row_pizza.xml
│       │   └── activity_pizza_detail.xml
│       ├── mipmap/
│       │   ├── pizza1.jpg
│       │   ├── pizza2.jpg
│       │   └── ... (pizza3 à pizza10)
│       └── values/
│           ├── strings.xml
│           ├── colors.xml
│           └── styles.xml
└── build.gradle
```
### Démonstration



https://github.com/user-attachments/assets/111e554e-90da-4fab-bb64-a72834e35f22


### Composants principaux

####  Modèle de données
- **Produit.java** : Classe représentant une pizza avec ses attributs
  - ID auto-incrémenté
  - Nom, prix, durée de préparation
  - Image, ingrédients, description, étapes

####  Couche de persistance
- **IDao.java** : Interface générique pour les opérations CRUD
- **ProduitService.java** : Implémentation en mémoire (Singleton) avec données pré-remplies

####  Interface utilisateur
- **SplashActivity** : Écran de démarrage (2 secondes)
- **ListPizzaActivity** : Liste des pizzas avec ListView
- **PizzaDetailActivity** : Détails complets d'une pizza

####  Adaptateur
- **PizzaAdapter.java** : Lie les données des pizzas à la ListView

##  Fonctionnalités

### Écrans de l'application

1. **Splash Screen** 
   - Affichage pendant 2 secondes
   - Logo de l'application

2. **Liste des pizzas** 
   - Affichage sous forme de liste
   - Chaque item montre : image, nom, durée, prix
   - Layout : `row_pizza.xml`

3. **Détails d'une pizza** 
   - Informations complètes : ingrédients, description, étapes
   - Layout scrollable pour contenir tout le contenu
   - Layout : `activity_pizza_detail.xml`

### Données incluses
L'application contient 10 recettes de pizzas pré-définies :
- Barbecued Chicken Pizza
- Spinach Pizza
- Bruschetta Pizza
- Deep-Dish Sausage Pizza
- Homemade Pizza
- Pesto Chicken Pizza
- Loaded Mexican Pizza
- Bacon Cheeseburger Pizza
- Pizza Margherita
- Pepperoni-Sausage Stuffed Pizza

##  Configuration technique

##  Utilisation

### Navigation
1. **Démarrage** → Splash Screen automatique
2. **Liste** → Affichage de toutes les pizzas
3. **Détails** → Clic sur un item pour voir les détails complets



##  Améliorations possibles
- Ajout d'une fonction de recherche
- Possibilité d'ajouter/supprimer des recettes
- Système de favoris
- Partage des recettes
- Version avec base de données persistante

---

##  Encadrement & Réalisation 
**Encdré par**:Mr.LACHGAR mohammed
<br>
**Réalisée par**:BENZIAT hana
