## Le Modèle

Le fichier modele.js joue le rôle du modèle dans notre application, Il récupère les informations demandées par le Contrôleur.

Notre stockage, store.js, va lui jouer son rôle de “base de données” en offrant des méthodes de recherche, sauvegarde, suppression, attribution d’id unique.

Ainsi notre Modèle va appliquer les demandes du Contrôleur sur le stockage, comme créer une nouvelle tâche (Create), lire les tâches demandées (Read), mettre à jour la tâche demandée (Update) ou encore la supprimer (Delete). Il pourra aussi retourner le nombre de tâches présentes dans le stockage (getCount).


| méthode | arguments | description |
|---|---|---|
| create | Titre (string)\s\sCallback (function) | créer un todo avec un titre (ex: "Faire des pâtes") |
