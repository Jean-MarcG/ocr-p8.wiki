<p>Liste des différentes améliorations apportées au code de l'application :</p>

<ul>
<li>
<a href="#correction-des-bugs">Correction des bugs</a>
</li>
<ul>
<li><a href="#controllerjs---additem---faute-de-frappe"><code>controller.js - addItem()</code> </a>- Faute de frappe</li>
<li><a href="#storejs---save---création-des-id"><code>store.js - save()</code></a> - Création des ID</li>
<li><a href="#indexhtml---Correction du bug qui empêchait le 'Toggle All' au clic sur la flèche du champ de saisie"><code>index.html - id="toggle-all"</code></a> - Il manquait un id à la checkbox située à gauche du champ de saisie principal</li>
<li><a href="#assets---Ajout d'un favicon pour ne plus avoir d'erreur 404"><code>favicon.ico</code></a> - Les navigateurs cherchent par défaut un fichier favicon.ico à la racine du site si aucun favicon n'est mentionné dans les meta du site. Cela implique dont une erreur 404.</li>
</ul>
</li>
<li>
<a href="#simplification-du-code">Simplification du code</a>

<h2><a id="user-content-correction-des-bugs" class="anchor" href="#correction-des-bugs"</a>Correction des bugs</h2>
<h3><a id="user-content-controllerjs---additem---faute-de-frappe" class="anchor" href="#controllerjs---additem---faute-de-frappe" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></a><code>controller.js - addItem()</code> - Faute de frappe</h3>

<p>Le premier bug corrigé correspondait à une faute de frappe sur le nom de la méthode <code>addItem()</code> (<code>adddItem()</code>). Ce bug empêchait tout simplement la création de nouvelles tâches.</p>

```
Controller.prototype.addItem = function (title) { // avant : adddItem
	var self = this;

	if (title.trim() === '') {
		return;
	}

	self.model.create(title, function () {
		self.view.render('clearNewTodo');
		self._filter(true);
	});
};
```


