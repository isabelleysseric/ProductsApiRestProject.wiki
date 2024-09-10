<h1 align="center">API-Rest pour la Gestion de Produits</h1><br>
<p align="center">
  <img src="https://github.com/isabelleysseric/ProductsApiRestProject/blob/master/doc/images/user-interface.png" 
       alt="Products Api Rest interface"/>
</p>  

<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/ProductsApiRestProject/">
    <img src="https://img.shields.io/badge/Repo-Products_API_Rest_Project-green?style=for-the-badge&logo={ProductsApiRestProject}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/ProductsApiRestProject/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Products_API_Rest_Project-green?style=for-the-badge&logo={ProductsApiRestProject}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br/>
  
</h2>
<br/>


## Auteur
[Isabelle Eysseric](https://github.com/isabelleysseric)
<br/>
<br/>


## Description du projet

API-Rest pour la Gestion de Produits est une API RESTful construite avec ASP.NET Core qui permet de gérer deux entités principales : `Produits` and `Items`. Ce projet comprend également une documentation complète générée avec Sphinx, disponible dans plusieurs formats, notamment HTML et PDF..


## Table des matières

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
  - [Prérequis](#prérequis)
  - [Cloner le référentiel](#cloner-le-referentiel)
  - [Installer les dépendances](#installer-les-dependances)
- [Utilisation](#Utilisation)
  - [Points de terminaison de l'API](#points-de-terminaison-de-l'API)
    - [Éléments](#elements)
    - [Produits](#produits)
  - [Exemples de requêtes](#exemples-de-requetes)
    - [Récupérer tous les éléments](#Recuperer-tous-les-elements)
    - [Ajouter un nouveau produit](#ajouter-un-nouveau-produit)
- [Génération de la documentation](#generation-de-la-documentation)
  - [Documentation HTML](#documentation-html)
  - [Documentation PDF](#documentation-pdf)
- [Contribution](#contribution)
- [Licence](#licence)



## Fonctionnalités

- **Gestion des éléments**:
  
  - Récupérer tous les éléments
  - Récupérer un élément spécifique par ID
  - Ajouter un nouvel élément
  - Mettre à jour un élément existant
  - Supprimer un élément


- **Gestion des produits**:
  
  - Récupérer tous les produits
  - Récupérer un produit spécifique par ID
  - Ajouter un nouveau produit
  - Mettre à jour un produit existant
  - Supprimer un produit


- **Documentation**:
  
  - Documentation du projet générée avec Sphinx.
  - Formats disponibles : HTML, PDF.



## Installation


### Prérequis

- [.NET Core SDK](https://dotnet.microsoft.com/download)
- [Python 3.x](https://www.python.org/downloads/) and [pip](https://pip.pypa.io/en/stable/installation/)
- [Sphinx](https://www.sphinx-doc.org/en/master/) and [sphinx-intl](https://sphinx-intl.readthedocs.io/en/latest/) (for documentation)
- [MikTeX](https://miktex.org/download) (Windows) or [TeX Live](https://www.tug.org/texlive/) (Linux/macOS) for PDF generation


### Cloner le referentiel

```bash
git clone https://github.com/your-username/ProductsApiRestProject.git
cd ProductsApiRestProject
```

### Installer les dépendances

Installer les dépendances .NET :

```bash
dotnet restore
```

Installer les dépendances Python pour Sphinx :

```bash
pip install -r requirements.txt
```


## Utilisation

Pour démarrer l'API, exécutez la commande suivante :

```bash
dotnet run
```

'API sera accessible à l'adresse `http://localhost:5000`.


### Points de terminaison de l'API


#### Éléments

| Methode | Point de terminaison | Description                            |
| ------- | -------------------- | -------------------------------------- |
| GET     | `/api/items`         | Récupérer tous les éléments            |
| GET     | `/api/items/{id}`    | Récupérer un élément spécifique par ID |
| POST    | `/api/items`         | Ajouter un nouvel élément              |
| PUT     | `/api/items/{id}`    | Mettre à jour un élément existant      |
| DELETE  | `/api/items/{id}`    | Supprimer un élément                   |


#### Produits

| Methode | Point de terminaison | Description                            |
| ------- | -------------------- | -------------------------------------- |
| GET     | `/api/products`      | Récupérer tous les éléments            |
| GET     | `/api/products/{id}` | Récupérer un élément spécifique par ID |
| POST    | `/api/products`      | Ajouter un nouvel élément              |
| PUT     | `/api/products/{id}` | Mettre à jour un élément existant      |
| DELETE  | `/api/products/{id}` | Supprimer un élément                   |


### Exemples de requêtes


#### Récupérer tous les éléments

```bash
curl -X GET http://localhost:5000/api/items
```


#### Ajouter un nouveau produit

```bash
curl -X POST http://localhost:5000/api/products \
-H "Content-Type: application/json" \
-d '{
  "name": "New Product",
  "description": "This is a new product",
  "price": 19.99
}'
```



## Génération de la documentation


### Documentation HTML

Pour générer la documentation au format HTML :

```bash
sphinx-build -b html source/ _build/html
```

Les fichiers HTML seront disponibles dans le répertoire `_build/html` directory.


### Documentation PDF

Pour générer la documentation au format PDF, assurez-vous d'avoir une distribution LaTeX installée (MikTeX ou TeX Live).

```bash
sphinx-build -b latex source/ _build/latex
cd _build/latex
pdflatex ProductsApiRestProject.tex
```The PDF file will be generated in the `_build/latex` directory.
```



## Structure du Projet

```
ProductsApiRestProject/
│
├── doc/
│   └── locale/
│       ├── .doctrees/
│       ├── en/
│       ├── fr/
│       ├── index.pot
│       ├── installation.pot
│       └── usage.pot
│
├── source/
│   ├── _static/
│   ├── _templates/
│   ├── conf.py
│   ├── index.rst
│   ├── installation.rst
│   └── usage.rst
│
├── Controllers/
│   ├── HomeController.cs
│   ├── ItemsController.cs
│   └── ProductsController.cs
│
├── Models/
│   ├── ItemDto.cs
│   └── ProductDto.cs
│
├── Services/
│   ├── ItemService.cs
│   ├── IItemService.cs
│   ├── ProductService.cs
│   └── IProductService.cs
│
├── wwwroot/
│   └── favicon.ico
│
│── .gitignore
│── make.bat
├── Makefile
├── ProductsApiRestProject.csproj
├── Startup.cs
├── Program.cs
└── README.md
```

Ce fichier `README.md` est conçu pour être complet et convivial, fournissant toutes les informations nécessaires pour installer, utiliser et contribuer à `MyApiProject`.



## Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le dépôt.
2. Créez une nouvelle branche pour votre fonctionnalité (`git checkout -b feature/your-feature`).
3. Validez vos modifications (`git commit -am 'Add a new feature'`).
4. Pousser la branche (`git push origin feature/your-feature`).
5. Créez une Pull Request.

Veuillez suivre les conventions de codage et documenter vos modifications.



## Licence

Ce projet est sous licence MIT. Consultez le fichier [LICENSE](https://github.com/isabelleysseric/ProductsApiRestProject/blob/master/LICENSE) pour plus de détails.


