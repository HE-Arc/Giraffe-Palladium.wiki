**Giraffe Palladium**

Membres du groupe :
- Allemann Jonas
- Chappuis Sébastien
- Stouder Xavier

# Liens importants
- Description du projet : https://github.com/HE-Arc/slides-devweb/wiki/Projets-2022-2023
- Site de production : https://giraffepalladium.k8s.ing.he-arc.ch/
> Le site est automatiquement déployé en production lors de push sur le dépôt git du projet

# Contenu du wiki

- [Cahier des charges](./Cahier-des-charges)
- [Maquettes](./Maquettes)
- [Schéma](./Schemas)

# Logiciels et versions

## Serveur
| Nom | Version (local) | Version (VM) |
|---|-----|---|
| PHP | 8.1.0 | TODO |
| MySql | 5.7.36 | TODO |
| Apache | 2.4.51 | - |
| NGINX | - | TODO |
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


### Bibliothèques Composer
Aucune spécifique en dehors des dépendances automatiques lors de la création d'un projet **Laravel**

# Commandes utiles
- Après avoir clone le projet : `composer install`


