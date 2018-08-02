Cette application repose sur le modèle MVC (Model, View, Controller) et n’utilise aucune librairie javaScript externe.

Le pattern MVC permet de bien organiser son code source, le but étant de séparer la logique du code en trois parties que l'on retrouve dans des fichiers distincts.

- Modèle : cette partie gère les données de l’application. Son rôle est d'aller récupérer les informations « brutes » dans le local storage, de les organiser et de les assembler pour qu'elles puissent ensuite être traitées par le contrôleur.

- Vue : cette partie se concentre sur l'affichage. Les écouteurs d'événements y sont déclarés. Elle ne fait presque aucun calcul et se contente de transmettre les données liées aux événements et de recevoir des données pour savoir ce qu'elle doit afficher, notamment via Template qui lui fournira l’ensemble du code HTML dont elle a besoin. 

- Contrôleur : cette partie gère la logique du code qui prend des décisions. C'est en quelque sorte l'intermédiaire entre le modèle et la vue : le contrôleur va demander au modèle les données, les analyser, prendre des décisions et renvoyer ces données à afficher à la vue.
\s\s
\s\s
![Modèle MVC](https://github.com/Geoffrey013/oc-p8-/blob/master/docs/screenshots/mvc-model.jpg)