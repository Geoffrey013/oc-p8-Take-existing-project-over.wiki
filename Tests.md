## Les tests fonctionnels - [controllerSpec.js](https://github.com/Geoffrey013/oc-p8-Take-existing-project-over/blob/master/test/ControllerSpec.js)

Afin d'assurer sereinement les évolutions de l'application, des tests ont été rédigés. Au fur et à mesure de l'évolution de  l'application, les tests fonctionnels permettent de s'assurer que les modifications n'impactent pas les autres fonctionnalités par régression.

Dans cette application, un ensemble de tests à été mis en place grâce à l'outil "Jasmine". Cet outil va permettre d'espionner les différentes fonctionnalités de l'application et de s'assurer qu'elles répondent bien au attentes

### Exemple de test

`describe('routing', function () {

      it('should show completed entries', function () {`
            
            var completedTodo = {title: 'my todo', completed: true};

            setUpModel([completedTodo]);

            subject.setView('#/completed');

            expect(model.read).toHaveBeenCalledWith({completed: true}, jasmine.any(Function));

            expect(view.render).toHaveBeenCalledWith('showEntries', [completedTodo]);
      });`
});



