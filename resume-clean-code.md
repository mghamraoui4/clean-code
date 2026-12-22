# Clean Code — Résumé des chapitres 2, 3, 4 et 6

**Livre :** *Clean Code: A Handbook of Agile Software Craftsmanship*, Robert C. Martin (Uncle Bob)

Les numéros de pages sont ceux du livre. Le résumé est rédigé avec mes propres mots.

---

## Chapitre 2 — Meaningful Names (pp. 17-30)

**Idée centrale.** Un nom doit répondre à trois questions : pourquoi la chose existe, ce qu'elle fait et comment on l'utilise. Si un nom a besoin d'un commentaire pour être compris, il ne remplit pas son rôle. Bien nommer prend du temps, mais en fait gagner à tous ceux qui liront le code ensuite.

**Règles principales**
- **Révéler l'intention** : le nom dit ce que représente la valeur, sans qu'il faille deviner.
- **Éviter la désinformation** : ne pas appeler « liste » un conteneur qui n'en est pas une, ni utiliser des noms qui évoquent autre chose (par exemple des noms de plateformes).
- **Faire des distinctions réelles** : des noms comme `a1`, `a2` ou des mots de bruit (`Info`, `Data`) n'apportent aucune différence de sens.
- **Noms prononçables et recherchables** : on peut en parler à voix haute et les retrouver facilement avec une recherche. Une constante nommée vaut mieux qu'un nombre brut.
- **Pas d'encodages** : pas de notation hongroise ni de préfixes de type ou de portée.
- **Pas de traduction mentale** : le lecteur ne doit pas convertir un nom en un autre. Une lettre seule n'est acceptable que pour un petit compteur de boucle.
- **Classes = noms, méthodes = verbes** (`Customer`, `postPayment`). On évite les classes `Manager`, `Processor`, `Data`, `Info`.
- **Un mot par concept** : ne pas mélanger `fetch`, `retrieve` et `get` pour la même idée.
- **Noms du domaine technique, sinon du domaine métier** : un lecteur programmeur comprend `JobQueue` ou `AccountVisitor` ; à défaut, on prend le vocabulaire du métier.
- **Ajouter du contexte** : regrouper `prénom`, `rue`, `ville`… dans une classe `Adresse` plutôt que de les laisser isolés.

**À retenir.** Bien nommer demande du vocabulaire et une culture commune dans l'équipe, autant que de la technique. On n'hésite pas à renommer quand on trouve mieux.

---

## Chapitre 3 — Functions (pp. 31-52)

**Idée centrale.** Les fonctions sont la première unité d'organisation d'un programme. Elles doivent être **petites**, **faire une seule chose** et le faire bien.

**Règles principales**
- **Petite taille** : les blocs `if`, `else`, `while` tiennent en une ligne, idéalement un appel de fonction bien nommé.
- **Une seule chose** : si on peut diviser une fonction en « sections » (déclarations, initialisation, traitement…), elle en fait trop.
- **Un niveau d'abstraction par fonction** : on ne mélange pas les idées de haut niveau et les détails. Le code se lit de haut en bas, comme un récit.
- **`switch`** : difficile à garder petit, car il fait par nature plusieurs choses. On le cache dans une classe de bas niveau et on s'appuie sur le polymorphisme.
- **Noms descriptifs** : une fonction courte avec un long nom explicite vaut mieux qu'un nom court et obscur.
- **Arguments** : zéro est l'idéal, puis un, puis deux. Trois sont à éviter, et plus de trois exigent presque toujours un objet qui les regroupe.
- **Arguments booléens** : ils signalent que la fonction fait deux choses selon la valeur du drapeau.
- **Pas d'effets de bord** : une fonction ne doit pas modifier en cachette un état extérieur. L'auteur les compare à des mensonges.
- **Pas d'argument de sortie** : un argument s'interprète naturellement comme une entrée.
- **Séparer commande et requête** : une fonction agit ou renseigne, pas les deux à la fois.
- **Exceptions plutôt que codes d'erreur** : on extrait le contenu des blocs `try/catch` dans leurs propres fonctions, car la gestion d'erreur est déjà « une chose ».
- **Ne pas se répéter** : la duplication est l'une des grandes sources de problèmes.
- **Un seul `return`** (programmation structurée de Dijkstra) : l'auteur nuance, la règle sert surtout aux grandes fonctions et devient moins utile quand elles sont petites.

**À retenir.** On écrit d'abord une version brute, puis on l'affine par refactorisation (découpage, renommage, suppression des doublons) en gardant des tests. Dans un système, les fonctions sont les verbes et les classes les noms du langage qu'on construit.

---

## Chapitre 4 — Comments (pp. 53-74)

**Idée centrale.** Les commentaires ne sont pas un bien en soi : au mieux ils sont un mal nécessaire. Ils servent à compenser notre incapacité à nous exprimer dans le code, et ils mentent souvent parce qu'ils vieillissent moins bien que le code qu'ils décrivent. Mieux vaut réécrire un mauvais code que le commenter.

**Bons commentaires**
- **Légaux** : droits d'auteur, licence.
- **Informatifs** : par exemple le format attendu d'une expression régulière.
- **Explication de l'intention** : pourquoi on a fait ce choix.
- **Clarification** d'un résultat qu'on ne peut pas modifier (bibliothèque tierce).
- **Avertissement sur les conséquences** (un test très long, par exemple).
- **`TODO`** : travail restant à faire.
- **Mise en valeur** d'un détail dont l'importance échappe au lecteur.
- **Javadoc** pour une API publique.

**Mauvais commentaires**
- **Marmonnements** : un commentaire qu'on n'est pas capable d'expliquer.
- **Redondants** : ils répètent ce que dit déjà le code.
- **Trompeurs** : légèrement faux ou imprécis.
- **Obligatoires** : une règle qui impose un commentaire pour chaque fonction ou variable.
- **Journaux de modifications** et signatures : le contrôle de version s'en charge.
- **Bruits** (« constructeur par défaut ») et séparateurs visuels.
- **Accolades fermantes commentées** : signe de fonctions trop longues.
- **Code mis en commentaire** : on le supprime, l'historique le conserve.
- **Informations locales ou excessives** : un commentaire ne décrit que ce qui est près de lui.

**À retenir.** Avant d'écrire un commentaire, on se demande si un meilleur nom ou une fonction extraite suffirait.

---

## Chapitre 6 — Objects and Data Structures (pp. 93-102)

**Idée centrale.** On garde les variables privées pour pouvoir changer d'implémentation librement. Ajouter des accesseurs (`get`/`set`) sur chacune revient pourtant à les exposer. Cacher l'implémentation passe par des **abstractions** : une classe expose ce qui compte (par exemple le pourcentage de carburant restant), pas la façon dont c'est stocké.

**Objets et structures de données : deux notions opposées**
- Les **objets** cachent leurs données derrière des abstractions et exposent des fonctions pour les manipuler.
- Les **structures de données** exposent leurs données et n'ont presque pas de comportement.

**L'anti-symétrie, ou le compromis central**
- Le code **procédural** (structures + fonctions) facilite l'ajout de nouvelles fonctions sans toucher aux structures, mais rend difficile l'ajout de nouveaux types de données.
- Le code **orienté objet** facilite l'ajout de nouveaux types sans toucher aux fonctions existantes, mais rend difficile l'ajout de nouvelles fonctions.
- Il n'y a donc pas de bonne réponse unique. Le livre rappelle que l'idée selon laquelle tout doit être un objet est un mythe. On choisit selon ce qui est le plus susceptible de changer.

**Loi de Déméter.** Un module ne doit pas connaître l'intérieur des objets qu'il manipule : une méthode ne parle qu'à ses proches voisins (« parler à ses amis, pas à des inconnus »).
- Les chaînes d'appels du type `a.getB().getC().faire()` sont appelées « train wrecks » et sont à éviter.
- Les **hybrides** (moitié objet, moitié structure) cumulent les inconvénients des deux.
- La solution est de demander à l'objet de faire le travail plutôt que de fouiller dans ses détails.

**Objets de transfert de données (DTO).** Ce sont des classes sans comportement, aux variables publiques, utiles pour échanger des données (base de données, messages, API). Les *Active Records* en sont une forme, à traiter comme des structures de données sans y ajouter de règles métier.

**À retenir.** Choisir entre objets et structures de données selon ce qui va évoluer, et ne pas exposer les détails internes.

---

## Conclusion

Les quatre chapitres visent le même but : un code lisible, qui explique sa propre intention. Cela passe par des noms précis, des fonctions courtes à responsabilité unique, des commentaires rares mais utiles, et une encapsulation bien choisie des données.
