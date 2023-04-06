Une implémentation de LispE pour WebAssembly

Il est désormais possible d'enrichir vos programmes JavaScript avec Lisp. Vous pouvez exécuter des instructions telles que `(geometric_distribution 20 0.3)` directement dans votre code JS et obtenir un _Int32Array_ contenant le résultat de cette fonction.

Nous proposons (voir ci-dessous) un _playground_ pour tester LispE dans votre navigateur préféré. En particulier, [index.html](https://github.com/naver/lispe/tree/master/binaries/wasm/index.html) vous montre comment intégrer cette bibliothèque dans votre code.

## Qu'est-ce que WebAssembly?

JavaScript a certaines limitations, malgré des progrès significatifs, qui le rendent inutilisable pour certaines applications telles que les jeux ou l'apprentissage automatique. Le W3C a donc proposé un nouveau type de code : le _WebAssembly_ pour résoudre ces problèmes. WebAssembly est un format binaire, un _bytecode_ que les navigateurs d'aujourd'hui peuvent compiler et exécuter. Il fonctionne comme une extension de JavaScript et peut approcher les performances des applications natives, bien que selon certaines [études](https://www.arxiv-vanity.com/papers/1901.09056/), les performances soient généralement de 10 % à 60 % moins rapides que le programme C++ correspondant. Surtout, ce _bytecode_ est maintenant devenu une cible de compilation pour les langages de programmation les plus courants tels que C++ ou Java. Ainsi, il est maintenant possible de prendre un code C++ existant et de le compiler en WebAssembly.

### Emscripten : C++ vers WASM (WebAssembly)

Il existe plusieurs solutions pour compiler vers WebAssembly aujourd'hui, et l'une des plus connues est [Emscripten](https://developer.mozilla.org/en-US/docs/WebAssembly/C_to_wasm). Emscripten est basé sur le compilateur LLVM, mais offre en résultat non seulement une bibliothèque WASM (WebAssembly), mais aussi des fichiers HTML et JS pour l'utiliser.

C'est l'outil que nous avons utilisé pour transformer LispE en une bibliothèque WebAssembly. Notez que nous nous sommes inspirés de [_Pragmatic compiling of C++ to WebAssembly. A Guide._](https://medium.com/@tdeniffel/pragmatic-compiling-from-c-to-webassembly-a-guide-a496cc5954b8) pour commencer ce projet.