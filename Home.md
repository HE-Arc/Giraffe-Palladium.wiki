**Giraffe Palladium**

# Comité de pilotage

Membres du groupe :
- Allemann Jonas
- Chappuis Sébastien
- Stouder Xavier

Superviseurs :
- Wohlfahrt Alexander
- Grunenwald David

# Liens importants
- Description du projet : https://github.com/HE-Arc/slides-devweb/wiki/Projets-2022-2023
- Site de production : https://giraffepalladium.k8s.ing.he-arc.ch/
> Le site est automatiquement déployé en production lors de push sur le dépôt git du projet

# Contenu du wiki

- [Cahier des charges](./Cahier-des-charges)
- [Maquettes](./Maquettes)
- [Schémas](./Schemas)

# Présentation

[Présentation.pptx](https://github.com/HE-Arc/Giraffe-Palladium/files/10286468/Presentation.pptx)

[Présentation.mp4](https://user-images.githubusercontent.com/80265286/209124718-fef689f7-673d-4427-a26c-b12862824868.mp4)

# Logiciels et versions

## Serveur
| Nom | Version (local) | Version (VM) |
|---|-----|---|
| PHP | 8.1.0 | 8.1.0 |
| MySql | 5.7.36 | 8.0.30 |
| Apache | 2.4.51 | - |
| NGINX | - | 1.18.0 |
| PHPMyAdmin | 5.1.2 | - |

## Logiciels pour la documentation
| Nom | Version | Utilité |
|---|-----|---|
| [dbdiagram.io](http://dbdiagram.io/)| Outil en ligne | Pour le diagramme de la BdD |
| [Draw.io](https://app.diagrams.net/) | 20.3.0 | Pour les maquettes, schémas |
| Excel | Office 365 | Pour le schéma d'intéraction |
| Doxygen | 1.9.4 | Pour la génération de la documentation de l'API |
| Graphviz | 5.0.0 | Pour les graphiques utilisé par Doxygen |

## Logiciels pour le développement
| Nom | Version | Utilité |
|---|-----|---|
| VS Code | 1.72.2 | IDE pour le développement
| Git | 2.38.0 | Pour le gestionnaire de version, couplé avec GitLab |
| Composer | 8.1.0 | Librairies + Mise en place du projet Laravel |
| Laravel Framework | 9.36.4<br>(`php artisan --version`) | Framework utilisé pour le projet
| XAMPP | 3.3.0 | Pour le serveur local (PHP, BdD, etc.) |


### Bibliothèques Composer
Aucune spécifique en dehors des dépendances automatiques lors de la création d'un projet **Laravel**

# Commandes utiles
## Getting started
- Après avoir clone le projet : 
  - `composer install` (installation des dépendances)
  - Faire une copie du fichier `.env.exemple` vers `.env` (à la racine du projet), puis changer : 
    - `DB_DATABASE=GiraffePalladium` (ou tout autre nom de BDD)
    - `DB_USERNAME=root`
  - `php artisan key:generate` (génération de la clé d'application)
  - `php artisan migrate` (créé la structure de la BDD)
  - `php artisan db:seed` (envoie des données tests sur la BDD)

## Fast forward merge yourbranch -> main
```bash
git checkout main
git merge --ff-only yourbranch
git push
```

### Wtf ?
L'UI de GitHub supporte trois méthodes de merge :
1. Merge pull request --> conserve la signature, mais génère un commit de merge et laisse un historique non linéaire
2. Squash and merge --> conserve la signature, mais fusionne tous les commits en un seul
3. Rebase and merge --> conserve les commits et l'historique linéaire, mais détruit la signature en réécrivant tous les commits précédents.

Du coup si on veut conserver les commits, leur signature et garder un historique flat : fast-forward merge.


# Comptes
Sur le site mis en ligne, les comptes ont été généré une fois de manière aléatoire grâce aux [`seeders`](https://github.com/HE-Arc/Giraffe-Palladium/blob/main/database/seeders/UserSeeder.php) et la [`factory`](https://github.com/HE-Arc/Giraffe-Palladium/blob/main/database/factories/UserFactory.php) qui utilise la fonction `fake()` de Laravel.
- Leur adresse mail (`@exemple.`) est visible sur la page listant tous les utilisateurs. Quand à leur mot de passe, il s'agit de `password`.

Des comptes fixes ont également été créé _(simple et rapide de s'y connecter !)_ : 
- email : `1@1`; `2@2`; `3@3`
- mot de passe : `1`; `2`; `3`
- Des exemples de données (objets, partages, demandes) sont présent sur ces comptes.

Comme le site est disponible à tout le monde, il se peut que d'autres utilisateurs aient été créés.

# Déploiement automatique
Le déploiement automatique utilise [ssh-action](https://github.com/appleboy/ssh-action) pour se connecter au serveur et effectuer les commandes appropriées.
Cela nécessite la définition de secrets d'environnement (notamment la clé privée) sur GitHub, et l'ajout d'une clé publique sur le serveur.

Cependant, le serveur contient une tâche cron qui reset les clés autorisées toutes les minutes. Il est donc nécessaire de retirer cette tâche en supprimant la ligne présente dans le fichier ouvert par la commande `sudo crontab -e`.

# Sources
- Déploiement du site sur le Docker : [Projet Vapeur](https://github.com/HE-Arc/Vapeur/wiki/Manuel-du-developpeur)