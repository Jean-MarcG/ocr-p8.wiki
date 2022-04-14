<h1>
<a id="user-content-audit-de-performance-en-comparaison-avec-lapplication-todolistmenet" href="#audit-de-performance-en-comparaison-avec-lapplication-todolistmenet"></a>Audit de performance en comparaison avec l'application <a href="http://todolistme.net/">todolistme.net</a>
</h1>
<p>Nous allons présenter dans cette partie un comparatif de performance entre l'application <a href="http://todolistme.net/" rel="nofollow">todolistme.net</a> et notre application, <a href="http://to-do-list.folio-jmg.fr/" rel="nofollow">todolistapp</a>.</p>
<p>Pour plus de fidélité au niveau des tests de performance, nous avons hébergé notre application sur un serveur en ligne (hébergeur Infomaniak).</p>
<p>Les tests de performances ont été effectués avec Google Lighthouse.</p>
<h2>
<a id="user-content-résultats-google-lightouse" class="anchor" href="#r%C3%A9sultats-google-lightouse"></a>Résultats Google Lightouse</h2>
<p>Dans un premier temps nous pouvons comparer notre application à celle de notre concurrent. L'application concurrente obtient une note de 68/100 là où notre application obtient une note de 90/100 avant optimisation et 100/100 après optimisation.</p>
<table role="table">
<thead>
<tr>
<th>Todolistme.net</th>
<th>Notre application avant optimisation</th>
<th>Notre application après optimisation</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="https://camo.githubusercontent.com/44c22ea0e3577323643789a118d222f20fd29a39777e20a89a6281feae651c05/68747470733a2f2f692e696d6775722e636f6d2f7776745a4b69302e706e67" alt="Todolistme.net" data-canonical-src="https://i.imgur.com/wvtZKi0.png"></td>
<td><img src="https://user-images.githubusercontent.com/56036510/163411199-5e0d268d-4f3d-411f-a753-e8aea3fba942.png" alt="Notre application avant optimisation" data-canonical-src="https://i.imgur.com/djgEtUB.png"></td>
<td><img src="https://camo.githubusercontent.com/0b74bc4b8cc96424de5b5d087a33dd308f0f6baca3b87d17a2a2832a0b4b0657/68747470733a2f2f692e696d6775722e636f6d2f6375684d6535512e706e67" alt="Notre application après optimisation" data-canonical-src="https://i.imgur.com/cuhMe5Q.png"></td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-performance" class="anchor" href="#performance"></a>Performance</h2>
<p>Au niveau de la performance, notre application met 0.5s pour charger complétement et 2.7s pour todolistme.net.
Mais il ne faut pas oublier que todolistme.net offre plus de possibilités et charge des librairies en plus que nous n'utilisons pas.
Sur todolistme.net, plusieurs erreurs sont à régler, parmi elles:</p>
<ul>
<li>Supprimé le CSS non utilisé</li>
<li>Définir une dimension pour les images</li>
<li>La police d'écriture ne s'affiche pas avant qu'elle soit chargée</li>
</ul>
<p>Pour améliorer les performances de notre application est passer à une note de 100, le CSS non utilisé a été supprimé.</p>
<table role="table">
<thead>
<tr>
<th>Todolistme.net</th>
<th>Notre application avant/après</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="https://camo.githubusercontent.com/11118c30042937af92785423bb930f55efd1577af4b9d38203aac5b64189b899/68747470733a2f2f692e696d6775722e636f6d2f6d376c5633654d2e706e67" alt="Todolistme.net" data-canonical-src="https://i.imgur.com/m7lV3eM.png"></td>
<td>
<img src="https://camo.githubusercontent.com/5e545af2afe59197ae56b003b97fad563469055ad234215cf3f36961326bae71/68747470733a2f2f692e696d6775722e636f6d2f4f72706f4e444d2e706e67" alt="Notre application avant optimisation" data-canonical-src="https://i.imgur.com/OrpoNDM.png"><br><img src="https://camo.githubusercontent.com/bc1f60af4b6c430c7d5f7c3cbe763ba4ab13e9b86579af693d2e454763eec22f/68747470733a2f2f692e696d6775722e636f6d2f5471426e417a672e706e67" alt="Notre application après optimisation" data-canonical-src="https://i.imgur.com/TqBnAzg.png">
</td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-accessibility" class="anchor" href="#accessibility"></a>Accessibility</h2>
<p>Au niveau de l'accessibilité, todolistme.met à beaucoup d'erreurs facilement corrigeable. En voici quelques-unes:</p>
<ul>
<li>Le contraste entre le premier plan et l'arrière plan est insuffisant</li>
<li>Les <code>iframe</code> n'ont pas de titre</li>
<li>Les images n'ont pas d'attributs <code>alt</code>
</li>
<li>
<code>html</code> n'a pas d'attribut <code>lang</code>
</li>
</ul>
<p>Pour ce qui est de notre application l'erreur réglée pour passer à une note de 100:</p>
<ul>
<li>Le contraste entre le premier plan et l'arrière plan est insuffisant</li>
</ul>
<table role="table">
<thead>
<tr>
<th>Todolistme.net</th>
<th>Notre application avant/après</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="https://camo.githubusercontent.com/357d099fdaa1f8cec8167efb5e5bdcb6070a0169d97170bfcf3b4434da2bf32e/68747470733a2f2f692e696d6775722e636f6d2f43726f364941462e706e67" alt="Todolistme.net" data-canonical-src="https://i.imgur.com/Cro6IAF.png"></td>
<td>
<img src="https://camo.githubusercontent.com/b4427c6cc3aac97ce7c6adcd613beb4170ec087043ce884ba96ec06b98ab3e55/68747470733a2f2f692e696d6775722e636f6d2f6665355a4842392e706e67" alt="Notre application avant optimisation" data-canonical-src="https://i.imgur.com/fe5ZHB9.png"><br><img src="https://camo.githubusercontent.com/133bfa801f7c493a74f7ba646fa207a1d95e76e05fd0a56420f7c82f2f39dd24/68747470733a2f2f692e696d6775722e636f6d2f677432746a58382e706e67" alt="Notre application après optimisation" data-canonical-src="https://i.imgur.com/gt2tjX8.png">
</td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-best-practices" class="anchor" href="#best-practices"></a>Best Practices</h2>
<p>Concernant les meilleurs pratiques, todolistme.net ont un problème sur la confiance et la sécurité. Leur application n'utilise pas le protocole HTTPS (chiffrement SSL ou TLS) et utilise une librairie Javascript avec des failles de sécurité connues. <br>
De notre côté, seulement des erreurs mineures dans la console développeur. Tout a été régler en ajoutant un favicon(logo) sur le fichier HTML</p>
<table role="table">
<thead>
<tr>
<th>Todolistme.net</th>
<th>Notre application avant/après</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="https://camo.githubusercontent.com/aca57b0dbe8c033088e9770cb84fcb9208c8a10e9d3162b84e2c261f9ca90c35/68747470733a2f2f692e696d6775722e636f6d2f546878396457322e706e67" alt="Todolistme.net" data-canonical-src="https://i.imgur.com/Thx9dW2.png"></td>
<td>
<img src="https://camo.githubusercontent.com/8e3250ac51c913005dc79a768136e9e650a59c0cbe0aef1a8591ca16b7d4d80e/68747470733a2f2f692e696d6775722e636f6d2f423564375834782e706e67" alt="Notre application avant optimisation" data-canonical-src="https://i.imgur.com/B5d7X4x.png"><br><img src="https://camo.githubusercontent.com/769ef96710b5f0e18fc99ef0040585ab04b1c1bdf62b9fc645c3d3793b39baba/68747470733a2f2f692e696d6775722e636f6d2f654c776c3246332e706e67" alt="Notre application après optimisation" data-canonical-src="https://i.imgur.com/eLwl2F3.png">
</td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-seo" class="anchor" href="#seo"></a>SEO</h2>
<p>Pour ce qui est du SEO, todolistme.net à pas mal d'erreurs à corriger. Un problème de <em>Mobile Friendly est détecté</em> et peut être régler en ajoutant le tag <code>&lt;meta name="viewport"&gt;</code>. Nous pouvons aussi constater que les lien ne sont pas <code>crowlable</code> (Ce qui permet au robot des moteurs de recherches de mieux référencer les pages d'un site web). <br>
Pour notre application, l'ajout des tags <code>&lt;meta name="viewport"&gt;</code> et <code>&lt;meta name="description"&gt;</code> ont permis de passer d'une note de 78 à 100.</p>
<table role="table">
<thead>
<tr>
<th>Todolistme.net</th>
<th>Notre application avant/après</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="https://camo.githubusercontent.com/b0e7d0c6e06d8d4c7f4097f935ddfb59f58b8f4e5173edbfac20747d7bd9fff3/68747470733a2f2f692e696d6775722e636f6d2f444f66364c30642e706e67" alt="Todolistme.net" data-canonical-src="https://i.imgur.com/DOf6L0d.png"></td>
<td>
<img src="https://camo.githubusercontent.com/e83d10f604ec57036c781b2cb27644d2d7a72b9c4e21db6b77deb00f0215a675/68747470733a2f2f692e696d6775722e636f6d2f753259486a45432e706e67" alt="Notre application avant optimisation" data-canonical-src="https://i.imgur.com/u2YHjEC.png"><br><img src="https://camo.githubusercontent.com/2b8ad6e1e37cc393b6f49eb52bf0540a6014ec0036aef6a44ffe9a88a3be3af6/68747470733a2f2f692e696d6775722e636f6d2f4e6470457045532e706e67" alt="Notre application après optimisation" data-canonical-src="https://i.imgur.com/NdpEpES.png">
</td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-comparaison" class="anchor" href="#comparaison"></a>Comparaison</h2>
<p>Pour en finir avec cette comparaison des deux applications, nous pouvons découvrir que notre application est plus performante que celle du concurrent, mais que pour le moment todolistme.net offre plus de possibilités à son utilisateur et est donc plus gourmande. Malgré cela, les erreurs aperçu chez le concurrent ont été réglées sur notre application.</p>
<h2>
<a id="user-content-améliorations-possible-de-notre-application" class="anchor" href="#am%C3%A9liorations-possible-de-notre-application"></a>Améliorations possible de notre application</h2>
<p>Notre application a quelques points qui peuvent encore être améliorés.</p>
<ul>
<li>La création d'une session pour que l'utilisateur puisse récupérer sa liste depuis un autre appareil</li>
<li>Créer un système permettant à l'utilisateur de mieux organiser sa liste en créant plusieurs listes différentes</li>
<li>Permettre de partager sa liste pour qu'elle soit visible par d'autres utilisateurs</li>
</ul>
