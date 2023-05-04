# Questions fréquentes

## Différence entre  == et equals()  
L'opérateur == compare les références des objets, tandis que la méthode equals() compare le contenu des objets.
Si vous n'avez pas redéfini la méthode equals() dans votre classe Java personnalisée, la méthode héritée de la classe Object sera utilisée pour la comparaison d'objets. Cette méthode equals() compare les références des objets, tout comme l'opérateur ==.

Dans le cas des objets String en Java, la méthode equals() est redéfinie dans la classe String pour comparer le contenu des chaînes de caractères, plutôt que de se fier à la comparaison de références mémoire.
