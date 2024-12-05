## 1. Fonctionnalités SMART du programme
Le programme d’automatisation de gestion d’inventaire a été conçu pour être clair, efficace, et répondre à des objectifs précis. Les fonctionnalités ont été définies selon les critères SMART (Spécifiques, Mesurables, Atteignables, Réalistes, Temporelles).

### Importation des fichiers CSV
- Fusion automatique des fichiers CSV fournis par l’utilisateur en une base unique.
- Vérification des formats et des colonnes pour éviter les incohérences dans les données. 
- Gestion des erreurs : si un fichier est mal formaté, un message d'erreur clair est affiché.

### Recherche rapide dans l'inventaire
- **Critères de recherche** : Nom du produit, catégorie, ou plage de prix.
- Recherche flexible, insensible à la casse, pour plus de praticité.
- Affichage des résultats sous forme de tableau, avec la possibilité de sauvegarder les résultats dans un fichier.

### Analyse et création de rapports
- **Statistiques globales** : Valeur totale des stocks, nombre d’articles par catégorie.
- Export de rapports consolidés en fichiers Excel comprenant :
  - Une feuille "Statistiques" (résumé des données).
  - Une feuille "Données" (les produits fusionnés).
  - Une feuille "Graphique" (visualisation des quantités par catégorie).
- Graphiques générés à l’aide de Matplotlib pour une visualisation claire des stocks.

### Interface simple en ligne de commande
- Menu interactif pour une navigation intuitive.
- Messages d'erreur et confirmations détaillées pour guider l'utilisateur.

### Tests unitaires
- Vérification des fonctionnalités principales, incluant :
  - Importation des fichiers CSV.
  - Recherches par critères.
  - Génération des rapports (incluant les fichiers Excel et graphiques).
- Tests pour des cas limites, tels que des fichiers CSV vides ou mal formatés.

### Extensibilité
- Le code est structuré pour permettre une évolution future :
  - Intégration possible d’une base de données.
  - Ajout d’un système de notifications pour envoyer les rapports par mail.

### Limites connues
- Les recherches ne supportent pas encore les opérateurs avancés (par exemple, recherche par mot-clé combiné à une catégorie).
- Les colonnes des fichiers CSV doivent correspondre à un format attendu (Nom, Quantité, Prix, Catégorie). Une flexibilité future pourrait être introduite pour adapter automatiquement les noms de colonnes.

---

## 2. Rapport sur l’utilisation des outils d’IA

### Outils utilisés
1. **ChatGPT** : 
   - Utilisé pour générer des scripts de base, améliorer le code, et résoudre des problèmes techniques.
   - Exemple : Création des fonctions d'importation CSV et des graphiques, avec un focus sur les bonnes pratiques.
2. **GitHub Copilot** :
   - Utilisé pour compléter des blocs de code pendant l’écriture manuelle.
   - A accéléré le développement des tests unitaires et des boucles.
3. **Matplotlib** :
   - Génération des graphiques pour les rapports Excel.
   - Requiert l’utilisation d’une police Unicode compatible avec le signe "€" (DéjàVuSans, téléchargée et intégrée manuellement).

### Utilisation et expériences
- **Ce qui a bien fonctionné** :
  - Les suggestions de code pour les structures de base et les corrections rapides.
  - La génération de tests unitaires avec des exemples pertinents.
- **Difficultés rencontrées** :
  - Les colonnes des CSV mal définies dans le code généré, nécessitant des ajustements manuels.
  - Gestion des caractères spéciaux dans les graphiques (nécessité de configurer la police Unicode).
- **Exemple d'amélioration** :
  - ChatGPT a généré un script pour l'importation, mais il manquait des validations pour détecter les colonnes manquantes. Cette fonctionnalité a été ajoutée manuellement.

### Vidéo de Démonstation : 

https://github.com/user-attachments/assets/6ccf8141-32fe-47ca-9b9a-2cc946ebcfb7




