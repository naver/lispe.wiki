Une implémentation de LispE pour WebAssembly

Il est désormais possible d'enrichir vos programmes JavaScript avec Lisp. Vous pouvez exécuter des instructions telles que `(geometric_distribution 20 0.3)` directement dans votre code JS et obtenir un _Int32Array_ contenant le résultat de cette fonction.

Nous proposons (voir ci-dessous) un _playground_ pour tester LispE dans votre navigateur préféré. En particulier, [index.html](https://github.com/naver/lispe/tree/master/binaries/wasm/index.html) vous montre comment intégrer cette bibliothèque dans votre code.

## Qu'est-ce que WebAssembly?

JavaScript a certaines limitations, malgré des progrès significatifs, qui le rendent inutilisable pour certaines applications telles que les jeux ou l'apprentissage automatique. Le W3C a donc proposé un nouveau type de code : le _WebAssembly_ pour résoudre ces problèmes. WebAssembly est un format binaire, un _bytecode_ que les navigateurs d'aujourd'hui peuvent compiler et exécuter. Il fonctionne comme une extension de JavaScript et peut approcher les performances des applications natives, bien que selon certaines [études](https://www.arxiv-vanity.com/papers/1901.09056/), les performances soient généralement de 10 % à 60 % moins rapides que le programme C++ correspondant. Surtout, ce _bytecode_ est maintenant devenu une cible de compilation pour les langages de programmation les plus courants tels que C++ ou Java. Ainsi, il est maintenant possible de prendre un code C++ existant et de le compiler en WebAssembly.

### Emscripten : C++ vers WASM (WebAssembly)

Il existe plusieurs solutions pour compiler vers WebAssembly aujourd'hui, et l'une des plus connues est [Emscripten](https://developer.mozilla.org/en-US/docs/WebAssembly/C_to_wasm). Emscripten est basé sur le compilateur LLVM, mais offre en résultat non seulement une bibliothèque WASM (WebAssembly), mais aussi des fichiers HTML et JS pour l'utiliser.

C'est l'outil que nous avons utilisé pour transformer LispE en une bibliothèque WebAssembly. Notez que nous nous sommes inspirés de [_Pragmatic compiling of C++ to WebAssembly. A Guide._](https://medium.com/@tdeniffel/pragmatic-compiling-from-c-to-webassembly-a-guide-a496cc5954b8) pour commencer ce projet.

## Compilation

Nous avons compilé avec succès une version de LispE en une bibliothèque WebAssembly qui peut fonctionner sur n'importe quel navigateur Web. Cependant, nous avons rencontré des défis lors du portage de LispE vers WebAssembly, notamment en ce qui concerne la gestion des exceptions.

WebAssembly est un format binaire de bas niveau qui vise à fournir une exécution rapide et portable des applications Web. Cependant, WebAssembly n'a pas encore de prise en charge native de la gestion des exceptions. Au lieu de cela, il s'appuie sur JavaScript pour attraper et renvoyer les exceptions à l'aide d'une balise spéciale qui identifie le type et les données de l'exception.

Dans notre première version de la bibliothèque LispE WebAssembly, nous avons utilisé des blocs try/catch pour gérer les erreurs dans notre code. Cela a fonctionné correctement pour une version binaire, mais cela s'est avéré assez problématique dans WASM. Tout d'abord, c'était très lent car chaque exception devait passer par JavaScript et revenir à WebAssembly. Deuxièmement, ce n'était pas très élégant car chaque appel de fonction était enveloppé dans une fonction JS.

Nous avons écrit un programme LispE pour analyser notre code C++ et remplacer chaque bloc try/catch par un mécanisme plus simple, où une erreur est signalée en allouant un champ spécifique dans la classe principale de l'interpréteur. De cette façon, nous avons préservé notre code d'origine, tout en nous permettant de créer une version beaucoup plus rapide pour WASM.

Le résultat était assez frappant lorsque nous avons testé cette nouvelle version contre certains de nos scripts de test. Par exemple, lorsque nous avons exécuté notre interpréteur sur le script suivant: descente_stochastique, cela a pris 9 ms sur un iMac Intel, 153 ms avec la version WASM utilisant try/catch, et 20 ms avec la version WASM sans try/catch.

### Sortie

Le résultat de la compilation avec Emscripten consiste en une bibliothèque `lispe.wasm` et deux fichiers `lispe.hmtl` et `lispe.js`. Nous avons implémenté un quatrième fichier `lispe_functions.js` pour envelopper les fonctions exportées de la bibliothèque WASM en JavaScript (voir `lispe_functions.js`).

Le fichier `lispe.js`, qui est généré par `emstdk`, ne contient que le code minimal pour charger la bibliothèque et l'initialiser.

#### Fichiers WASM

Vous pouvez trouver tout le code nécessaire dans le répertoire wasm:

- `lispe.wasm` est la bibliothèque WebAssembly qui vous permet d'exécuter du code Lisp.
- `lispe.js` gère le chargement et l'initialisation de la bibliothèque WebAssembly.
- `lispe_functions.js` fournit les wrappers JS pour accéder aux fonctions exportées par lispe.wasm.
- `index.html` montre comment intégrer cette bibliothèque dans une page Web avec une interface de base pour expérimenter avec le langage.

## API JavaScript

Cette API a une fonctionnalité clé: elle implémente des méthodes qui renvoient des structures de données réelles qui peuvent être utilisées directement en JS. Ces fonctions peuvent renvoyer des valeurs numériques, des chaînes de caractères ou des tableaux de nombres et de chaînes. Ils peuvent également initialiser des variables dans l'interpréteur. Cela est particulièrement utile si vous voulez passer une grande chaîne ou un grand tableau au code au préalable. La plupart d'entre eux prennent des chaînes de caractères en entrée.

Nous avons également ajouté une fonction supplémentaire pour nettoyer l'interpréteur:

- `function callResetLispe()` cette fonction réinitialise l'interpréteur LispE.

Notez que le code et les variables créés dans LispE sont _persistants_, d'où la nécessité de pouvoir régénérer l'interpréteur lorsque cela est nécessaire. Ainsi, entre deux appels, les variables conservent leur valeur.

### Utilisation de la mémoire

Tout d'abord, il est important de noter que WebAssembly fonctionne dans un environnement sandbox, ce qui garantit que la mémoire ne peut pas être corrompue ou perdue pendant l'exécution du programme. Pour y parvenir, la mémoire disponible doit être définie lors de la compilation de WebAssembly en utilisant _emcc_. Nous avons compilé LispE avec les valeurs suivantes:

```
INITIAL_MEMORY=47972352 
STACK_SIZE=20971520

47,972,352 correspond à 732x65536 pages mémoire.
20,971,520 correspond à 320x65536 pages mémoire.
```

Il est essentiel de comprendre que cette mémoire sert non seulement d'espace d'exécution pour un programme WebAssembly, mais également de zone d'échange pour les fonctions exportées par la bibliothèque. Par conséquent, les arguments des fonctions WASM doivent être alloués dans cet espace mémoire spécifique.
