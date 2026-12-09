## Focus Area Selection

**Domaine choisi :** Format String Parsing & Specifier Resolution

**Pertinence dans printf :** Le parsing (lecture caractère par caractère) de la chaine de format est une étape importante dansun printf, vu que les arguments variadique n'ont auccun type ni aucun nombre connu (int _printf(const char *format, ...)); c'est le format qui va dire combien d'arguments lire, de quelle type c'est (int, char etc...) et dans quelle ordre, si un specifieur n'est pas ou mal reconnu, va_arg peut prendre un argument de mauvais type ou un arguments qui n'existe même pas, sa provoque un comportement indéfini. Le problème principale et que si le parsing échoue ou est incorrect, c'est tout le reste du processus qui en est touché

**Dans notre code :** Dans notre code, _printf parcourt le format et détecte le %, puis choose_printf_function résout le spécificateur grâce à un tableau de structures associant un caractère à un pointeur de fonction.

**Prompt donné a l'ia :**
"Agis comme un relecteur de code C. Voici le code complet de ma propre réimplémentation de printf (_printf) en C, compilée avec gcc -Wall -Werror -Wextra -pedantic -std=gnu89. Je voudrais que tu fasses une review de ce code et que tu me donnes ton avis sur la structure et la lisibilité du code, sur son exactitude logique, sur la sécurité mémoire et les aspects bas niveau, sur les cas limites et les comportements indéfinis, et enfin sur l'efficacité et les choix d'architecture. Ne réécris pas le code, ne l'optimise pas et ne corrige rien. Décris uniquement les problèmes que tu vois, où ils se trouvent (fichier et fonction) et pourquoi ce sont des problèmes. Puis une fois que c'est fait, éffectue plusieur teste pour voir les différences entre mon _printf et le vrais printf. + [Code complet de tout _printf]"

**Analyse IA :**
| Remarque de l'IA | Pourquoi |
|---|---|
| `va_end` oublié (`%` final) | Le retour anticipé intervient après `va_start`, sans appel à `va_end`. |
| Flags et largeurs non gérés | Les flags, largeurs et précisions ne sont pas pris en charge, mais cela dépend du cahier des charges du projet. |
| `INT_MIN` géré | Le test avec `-2147483648` donne le même résultat des deux côtés. |
| Échec de `malloc` renvoie `0` | `0` est également une valeur de retour valide, ce qui empêche de distinguer un échec d'allocation d'une conversion réussie. |
| `%%` correct | Le test affiche `%` des deux côtés, mais aucune analyse approfondie du comportement du parseur n'est effectuée. |
| Débordement de `count` | Nécessiterait plus de 2 milliards de caractères imprimés pour se produire avec un `int` de 32 bits. |
*(Tableau donné par l'IA ChatGPT).*

va_end oublié. L'IA a raison sur le fond : le return (-1) quand le format finit par % saute va_end. Mais parler de « fuite de ressources » est faux : c'est un comportement indéfini. Je n'ai pas vu d'effet visible, donc je ne peux pas prouver les conséquence.

Mon test _print: %05d donne %05d, printf donne 00042. L'IA parle de limitation importante, mais mon énoncé demande %%, %d, %s, %c, %i

Ce que l'IA n'a pas vu.

"abc%" : mon _printf affiche abc puis renvoie -1, alors que printf n'affiche rien.
Un spécificateur inconnu ne consomme aucun argument, donc les va_arg suivants sont décalés. Exemple : "%ld" affiche %ld (retour 3) alors que printf affiche 5 (retour 1).
"% d" : mon _printf affiche % d, alors que printf affiche 42.

Les tests on été faits sur mon vscode de base, avec ma propre fonction _printf comparé au vrais printf.
Je constate la différence sur "abc%" sans pouvoir l'expliquer avec certitude.


