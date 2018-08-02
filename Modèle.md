## Le Modèle

Le fichier modele.js joue le rôle du modèle dans notre application, Il récupère les informations demandées par le Contrôleur.

Notre stockage, store.js, va lui jouer son rôle de “base de données” en offrant des méthodes de recherche, sauvegarde, suppression, attribution d’id unique.

Ainsi notre Modèle va appliquer les demandes du Contrôleur sur le stockage, comme créer une nouvelle tâche (Create), lire les tâches demandées (Read), mettre à jour la tâche demandée (Update) ou encore la supprimer (Delete). Il pourra aussi retourner le nombre de tâches présentes dans le stockage (getCount).


| méthode | arguments | description |
|---|---|---|
| create | title(string) Callback(function) | créer un todo avec un titre (ex: "Faire des pâtes") |
| read | Query(string, number, object) Callback (function) | retourne un todo grâce à son id . retourne tous les todos existants si pas d’arguments |
| update | id (number) data (object) Callback (function) | met à jour un todos grâce à son id, et les données à mettre à jour |
| remove | id (number) Callback (function) | supprime un todo grâce à son id |
| removeAll | Callback (function) | supprime tous les todos du stockage |
| getCount | Callback (function) | retourne un objet avec le nombre de todos actifs, complétés, totaux, actuellement stockés |

