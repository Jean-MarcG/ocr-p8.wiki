<p>L'application est basée sur le modèle Model View Controller (MVC).</p>

<ul>
<li>Le modèle (Model) contient les données à afficher. ex: SQL</li>
<li>La vue (View) contient la présentation de l'interface graphique. ex: HTML &amp; CSS</li>
<li>Le contrôleur (Controller) contient la logique concernant les actions effectuées par l'utilisateur. ex: JavaScript</li>
</ul>
<h1>
<a id="user-content-javascript" href="#javascript"></a>Javascript</h1>
<h2>
<a id="user-content-appjs" href="#appjs"></a>app.js</h2>
<p>Permet d'instancier l'application avec la classe <code>Todo</code>.
On y instancie dans les arguments de son constructeur les classes nécessaires à son fonctionnement.</p>

```javascript
function Todo(name) {
    this.storage = new app.Store(name);
    this.model = new app.Model(this.storage);
    this.template = new app.Template();
    this.view = new app.View(this.template);
    this.controller = new app.Controller(this.model, this.view);
}
```

<p><code>setView()</code>: Permet de changer la vue en fonction de l'adresse actuelle.</p>
<h2>
<a id="user-content-helpersjs" href="#helpersjs"></a>helpers.js</h2>
<p>Aide pour la manipulation du DOM. Se substitue à l'utilisation d'une librairie.</p>
<p><code>window.qs</code>: Récupère les éléments html par leurs sélecteurs CSS. <code>qs</code> = Query Selector.</p>
<p><code>window.qsa</code>: Récupère tout les éléments html par leurs sélecteurs CSS. <code>qsa</code> = Query Selector All.</p>
<p><code>window.$on</code>: Lie un élément voulu à addEventListener.</p>
<p><code>window.$delegate</code>: Lie un gestionnaire d'évenement pour tout les éléments correspondant au sélecteur actuel ou futur, basé sur un élément racine.</p>
<p><code>window.$parent</code>: Trouver l'élément parent d'un élement html a partir d'un tag.</p>
<h2>
<a id="user-content-controllerjs" href="#controllerjs"></a>controller.js</h2>
<p>Modifie le modèle et la vue suivant les actions réalisées par l'utilisateur avec la classe <code>Controller</code>.</p>
<p><code>setView()</code>: Charge et initialise la vue.</p>
<p><code>showAll()</code>: Décoché au chargement. Récupère les tâches et les affiche dans la liste.</p>
<p><code>showActive()</code>: Fournit toutes les tâches actives.</p>
<p><code>showCompleted()</code>: Fournit toutes les tâches complètes.</p>
<p><code>addItem()</code>: A utiliser chaque fois qu'on veut ajouter une tâche. A insérer dans l'objet voulu, changera le DOM et sauvegarde la nouvelle tâche.</p>
<p><code>editItem()</code>: Déclenche l'édition d'une tâche.</p>
<p><code>editItemSave()</code>: Valide la fin de l'édition de la tâche.</p>
<p><code>editItemCancel()</code>: Annule l'édition de la tâche.</p>
<p><code>removeItem()</code>: Permet de supprimer la tâche du DOM et de storage par son ID.</p>
<p><code>removeCompletedItems()</code>: Supprime toutes les tâches finies du DOM et de storage.</p>
<p><code>toggleComplete()</code>: Donne l'ID du modèle et une checkbox, puis met à jour la tâche dans l'espace de stockage en fonction de l'état de la checkbox.</p>
<p><code>toggleAll()</code>: Bascule toutes les checkboxs en état on / off. A passer dans l'objet voulu.</p>
<p><code>_updateCount()</code>:Met à jour les endroits de la page qui changent en fonction du nombre de tâches restantes.</p>
<p><code>_filter()</code>: Refiltre la liste des tâches.</p>
<p><code>_updateFilterState()</code>: Met à jour l'état du filtre sélectionné.</p>
<h2>
<a id="user-content-modeljs" href="#modeljs"></a>model.js</h2>
<p>Permet de créer un nouvel objet <code>Model</code> et permettre la manipulation des informations dans <code>LocalStorage</code>.</p>
<p><code>create()</code>: Crée un nouvel modèle.</p>
<p><code>read()</code>: Trouve et retourne un modéle dans l'espace de stockage. Ne retourne rien si aucune requête est spécifiée.</p>
<p><code>update()</code>: met à jour une tâche.</p>
<p><code>remove()</code>: enlever une tâches du stockage.</p>
<p><code>removeAll()</code>: enlever tout les tâches du stockage.</p>
<p><code>getCount()</code>: retourne le nombre de tâches.</p>
<h2>
<a id="user-content-storejs" href="#storejs"></a>store.js</h2>
<p>Permet de créer une BDD temporaire avec la classe <code>Store</code> dans <code>LocalStorage</code>.</p>
<p><code>find()</code>: Trouve les tâches a partir d'une requête.</p>
<p><code>findAll()</code>: Retourne toute les tâches de l'espace de stockage.</p>
<p><code>save()</code>: Sauvegarde une tâche dans la BDD.</p>
<p><code>remove()</code>: Supprime une tâche de la BDD suivant son ID.</p>
<p><code>drop()</code>: Vide la BDD actuelle et crée une nouvelle BDD.</p>
<h2>
<a id="user-content-templatejs" href="#templatejs"></a>template.js</h2>
<p>Permet de créer le modèle par défaut avec la classe <code>Template</code>.</p>
<p><code>show()</code>: Crée les balises <code>&lt;li&gt;</code> de chaque tâches.</p>
<p><code>itemCounter()</code>: Compteur de tâches restantes.</p>
<p><code>clearCompletedButton()</code>: Affiche 'Clear completed' si les tâches complétées sont supérieur à 0.</p>
<h2>
<a id="user-content-viewjs" href="#viewjs"></a>view.js</h2>
<p>Permet la manipulation du DOM et fait la liaison entre le model et le controller. On utilise dans les méthodes les selecteurs créer dans <code>helpers.js</code>.</p>
<p><code>_removeItem</code>: Supprime une tâche.</p>
<p><code>_clearCompletedButton</code>: Affiche ou non 'Clear completed'.</p>
<p><code>_setFilter()</code>: Filtre les résultats suivant la page sélectionnée.</p>
<p><code>elementComplete()</code>: Définit si une tâche est complète ou non.</p>
<p><code>_editItem()</code>: Affichage lors de l'édition d'une tâche.</p>
<p><code>_editItemDone()</code>: Affichage lors de la fin de l'édition d'une tâche.</p>
<p><code>render()</code>: Permet de gérer l'affichage avec les fonctions suivantes:</p>
<ul>
<li>
<p><code>showEntries</code>: Affiche les tâches.</p>
</li>
<li>
<p><code>removeItem</code>: Supprime une tâche.</p>
</li>
<li>
<p><code>updateElementCount</code>: Met à jour le nombre de tâches.</p>
</li>
<li>
<p><code>clearCompletedButton</code>: Met à jour l'affichage de 'Clear completed'.</p>
</li>
<li>
<p><code>contentBlockVisibility</code>: Affiche ou non le footer.</p>
</li>
<li>
<p><code>toggleAll</code>: Bascule toutes les tâches.</p>
</li>
<li>
<p><code>setFilter</code>: Affiche le filtre voulu.</p>
</li>
<li>
<p><code>clearNewTodo</code>: Réinitialise le champ de saisie principal.</p>
</li>
<li>
<p><code>elementComplete</code>: Affiche une tâche complète.</p>
</li>
<li>
<p><code>editItem</code>: Choisit une tâche en cours d'édition.</p>
</li>
<li>
<p><code>editItemDone</code>: Ferme une tâche en cours d'édition.</p>
</li>
</ul>
<p><code>_itemId()</code>: Retourne l'ID d'une tâche.</p>
<p><code>_bindItemEditDone()</code>: Gère l'arrêt d'édition d'une tâche.</p>
<p><code>_bindItemEditCancel()</code>: Gère l'annulation d'édition d'une tâche.</p>
<p><code>bind()</code>: Gère le JavaScript suivant l'événement retourné.</p>
<h1>
<a id="user-content-css" href="#css"></a>CSS</h1>
<h2>
<a id="user-content-indexcss" href="#indexcss"></a>index.css</h2>
<p>Feuille de style de l'application.</p>
