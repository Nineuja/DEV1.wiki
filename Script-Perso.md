### Vandermeulen Arnaud 2TM1

### [Dossier Code source](https://github.com/Nineuja/DEV1/tree/main/Script%20Perso) 
### [Lien de la vidéo explicative](https://youtu.be/s0fsK0WTV54)

# Fonctionnalités SMART (générées par Claude AI)
Fusion de fichiers CSV

 - Spécifique : Fusionner tous les fichiers CSV d'un dossier d'entrée
 - Mesurable : Nombre total de fichiers fusionnés, nombre de lignes dans le fichier final
 - Atteignable : Méthode merge_csv_files() implémentée
 - Réaliste : Fonctionne avec des fichiers CSV standards à 4 colonnes
 - Temporel : Exécution immédiate lors du lancement du programme


Validation des fichiers CSV

 - Spécifique : Vérifier la structure des fichiers CSV (4 colonnes)
 - Mesurable : Nombre de fichiers valides/invalides
 - Atteignable : Méthode _validate_csv_file() implémentée
 - Réaliste : Validation simple basée sur le nombre de colonnes
 - Temporel : Validation avant la fusion des fichiers


Tri avancé des données

 - Spécifique : Trier et filtrer les données par différentes colonnes
 - Mesurable : Possibilité de trier/filtrer par nom, quantité, prix, catégorie
 - Atteignable : Méthode advanced_sort_method() avec multiple options
 - Réaliste : Interface interactive pour le tri et filtrage
 - Temporel : Filtrage et tri dynamiques en temps réel


Génération de rapport récapitulatif

 - Spécifique : Créer un rapport détaillé des données CSV
 - Mesurable : Calcul de statistiques (total d'articles, quantité totale, valeur totale)
 - Atteignable : Méthode generate_csv_report() générant un fichier texte
 - Réaliste : Analyse par catégorie avec détails
 - Temporel : Rapport généré avec horodatage


Gestion multi-plateforme des répertoires

 - Spécifique : Créer et gérer des répertoires de travail
 - Mesurable : Création de dossiers CSV-init, CSV-core, CSV-sort, CSV-recap
 - Atteignable : Méthodes _get_base_path() et _create_directories()
 - Réaliste : Compatible Windows, Mac, Linux
 - Temporel : Initialisation au démarrage du programme


Interface utilisateur interactive

 - Spécifique : Menu de navigation avec choix multiples
 - Mesurable : Options de tri, filtrage, rapport et sortie
 - Atteignable : Méthode run() avec boucle de menu
 - Réaliste : Validation des entrées utilisateur
 - Temporel : Interaction continue jusqu'à choix de quitter


Gestion des erreurs

 - Spécifique : Gestion personnalisée des erreurs d'input et de fichiers
 - Mesurable : Messages d'erreur détaillés
 - Atteignable : Exception personnalisée InputError
 - Réaliste : Capture et affichage des erreurs sans arrêt du programme
 - Temporel : Validation et gestion des erreurs en temps réel



Ces fonctionnalités SMART montrent que le script CSVMerger est bien conçu pour offrir une solution complète et flexible de manipulation de fichiers CSV, avec une emphase sur l'expérience utilisateur et la robustesse.

# Rapport IA
## Présentation de l'outil
- J'ai utilisé uniquement Claude AI. Il est très simple à utiliser et est très bien adapté au code. J'ai un peu essayé avec ChatGpt mais ça n'a pas du tout été concluant et j'ai abandonné très vite.
- Au niveau de l'utilisation, j'ai essayé de l'utiliser au maximum avec de petits incrément. Au départ en lui demandant de créer une base pour merge les données des fichiers CSV et les afficher en console. Puis je lui ai demandé d'ajouter le côté interactif en ligne de commande avec le tri directement ajouté. Après ça a été le tour de la génération de rapport. Et au milieu de tout ça, des petits prompts pour rectifier les petits problèmes que j'ai remarqué dans le code généré.
## Pros et Cons
- J'ai demandé les bonnes pratiques du python et il m'a cité quelque chose de très complet. Malheureusement, même en lui demandant de faire le code avec les bonnes pratiques, j'ai du réajuster pour convenir à PEP8

![1 bonne habitudes](https://github.com/user-attachments/assets/0afab7a7-d1b9-47fc-a618-e6a9b3501608)
-  Il comprends très bien les prompts avec plusieurs fonctionnalités à générer dedans.

![2 essai de prompt](https://github.com/user-attachments/assets/8036a54c-84de-43b1-882a-290c4affdde5)
- Je lui ai demandé de générer des petits CSV pour tester mon code et il l'a parfaitement fait !

![3 géné de test](https://github.com/user-attachments/assets/708d58c2-9c5c-4a53-a8e9-e50c24d4f6c4)
- A la fin de la génération du code, il en écrit les avantages, ce qui pourrait être amélioré dedans, etc ... C'est très agréable.

![4 avantages](https://github.com/user-attachments/assets/cee71b84-5c4f-44ef-9925-291417312052)
- J'ai eu la malchance d'être peu précis sur une demande (pour faire l'interface en ligne de commande) et il m'a généré le fait qu'il fallait lancer les options au lancement du script

![4 exemple mauvais de prompt](https://github.com/user-attachments/assets/f4e9c315-3651-4b89-b9af-9ee34d6a0967)
- J'ai aussi eu plein de mauvaise génération, mais généralement, le problème venait d'entre la chaise et le clavier.
- En dernier ce que j'ai à dire, c'est qu'il faut bien tester le script en entier. J'ai eu des micros erreurs de logiques, que j'ai patché en 2 heures car avec l'IA, on a très vite l'habitude de vérifier le code mais pas toujours en profondeur.
_ Enfin au niveau de l'utilisation de Claude AI, J'ai eu le problème que le nombre de prompts est limité en version gratuite, ce qui m'a posé des problèmes notamment dans des moments critiques de debug.





