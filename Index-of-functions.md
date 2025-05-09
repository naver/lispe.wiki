# Functions

Here is the list of functions available in _lispe_:

[@ : get value from a container at positions k1..kn](https://github.com/naver/lispe/wiki/5.2-Functions#--container-k1-k2-k3kn)

[@@: (@@ e i1 (i2)), i2 is optional](https://github.com/naver/lispe/wiki/5.2-Functions#extract-extract-e-i1-i2-i2-is-optional)

[@@@: (@@@ list shape k1...kn)](https://github.com/naver/lispe/wiki/5.2-Functions#atshape-atshape-container-shape-k1-k2-k3kn)

[and: (and cond1 cond2 cond3)](https://github.com/naver/lispe/wiki/5.2-Functions#and-and-cond1-cond2-cond3)

[andvalue: (andvalue cond1 cond2 value)](https://github.com/naver/lispe/wiki/5.2-Functions#andvalue-andvalue-cond1-cond2-value)

[apply: (apply fonc a1 a2...)](https://github.com/naver/lispe/wiki/5.2-Functions#apply-apply-fonc-a1-a2)

[at: (see @)](https://github.com/naver/lispe/wiki/5.2-Functions#at-at-container-k1-k2-k3kn)

[atshape: (extracts values in a flat list according to a shape)](https://github.com/naver/lispe/wiki/5.2-Functions#atshape-atshape-container-shape-k1-k2-k3kn)

[atomp: (atomp e)](https://github.com/naver/lispe/wiki/5.2-Functions#atomp-atomp-e)

[atoms: (atoms)](https://github.com/naver/lispe/wiki/5.2-Functions#atoms-atoms)

[bodies: (bodies name)](https://github.com/naver/lispe/wiki/5.2-Functions#bodies-bodies-name)

[block](https://github.com/naver/lispe/wiki/5.2-Functions#block)

[bappend: (bappend pathname list_of_shorts)](https://github.com/naver/lispe/wiki/5.2-Functions#bappend)

[bread: (bread pathname)](https://github.com/naver/lispe/wiki/5.2-Functions#bread)

[bwrite: (bwrite pathname list_of_shorts)](https://github.com/naver/lispe/wiki/5.2-Functions#bwrite)

[bytes: (bytes string)](https://github.com/naver/lispe/wiki/5.2-Functions#bytes)

[car, cdr, cadr...](https://github.com/naver/lispe/wiki/5.2-Functions#car-cdr-cadr-caadr)

[catch](https://github.com/naver/lispe/wiki/5.2-Functions#catch)

[check : (check CONDITION I1..In)](https://github.com/naver/lispe/wiki/5.2-Functions#check-check-condition-i1in)

[clone: clone structure](https://github.com/naver/lispe/wiki/5.2-Functions#clone-struct)

[complex: complex numbers](https://github.com/naver/lispe/wiki/5.2-Functions#complex)

[cond: (cond (cond1 instructions)...)](https://github.com/naver/lispe/wiki/5.2-Functions#cond-cond-cond1-action1-cond2-action2true-final_action)

[cons: (cons e l)](https://github.com/naver/lispe/wiki/5.2-Functions#cons-cons-e-l)

[consb: (consb l e)](https://github.com/naver/lispe/wiki/5.2-Functions#consb-consb-l-e)

[consp: (consp e)](https://github.com/naver/lispe/wiki/5.2-Functions#consp-consp-e)

[containerkeys : (containerkeys dict)](https://github.com/naver/lispe/wiki/5.2-Functions#containerkeys-containerkeys-dict)

[containervalues : (containervalues dict)](https://github.com/naver/lispe/wiki/5.2-Functions#containervalues-containervalues-dict)

[count object sub pos](https://github.com/naver/lispe/wiki/5.2-Functions#count-count-o-u-pos)

[cutlist list size](https://github.com/naver/lispe/wiki/5.2-Functions#cutlist-cutlist-lst-size)

[cyclicp: (cyclicp e)](https://github.com/naver/lispe/wiki/5.2-Functions#cyclicp-cyclicp-e)

[data: (data D1 D2 ..)](https://github.com/naver/lispe/wiki/5.2-Functions#data-define-data-structures)

[defmacro](https://github.com/naver/lispe/wiki/5.2-Functions#defmacro)

[deflib: Internal use of the interpreter](https://github.com/naver/lispe/wiki/5.2-Functions#deflib-internal-interpreter-use)

[defun: Function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defun-defun-label-param1-param2-code)

[dethread: Launching a thread](https://github.com/naver/lispe/wiki/5.2-Functions#dethread-dethread-label-param1-param2-code)

[defpat: pattern function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defpat-defpat-label-param1-param2-code)

[defpred: predicate pattern function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defpred-defpred-label-param1-param2-code)

[defprol: à la Prolog pattern function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defprol-defprol-label-param1-param2-code)

[defspace: defines a space](https://github.com/naver/lispe/wiki/5.2-Functions#defspace-defspace-name-)

[dictionary: creates a dictionary indexes on strings](https://github.com/naver/lispe/wiki/5.2-Functions#dictionary-dictionary-indexed-on-strings)

[dictionaryi: creates a dictionary indexes on integers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionaryi-dictionary-indexed-on-integers)

[dictionaryn: creates a dictionary indexes on numbers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionaryn-dictionary-indexed-on-numbers)

[dictionarytree: creates a dictionary ordered on strings](https://github.com/naver/lispe/wiki/5.2-Functions#dictionarytree-dictionary-indexed-on-sorted-strings
)

[dictionarytreei: creates a dictionary ordered on integers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionarytreei-dictionary-indexed-on-sorted-integers
)

[dictionarytreen: creates a dictionary ordered on numbers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionarytreen-dictionary-indexed-on-sorted-numbers
)

[droplist: (droplist condition list)](https://github.com/naver/lispe/wiki/5.2-Functions#droplist-droplist-condition-list)

[emptyp](https://github.com/naver/lispe/wiki/5.2-Functions#emptyp-checks-if-a-list-is-empty)

[endwith: (endwith str fnd)](https://github.com/naver/lispe/wiki/5.2-Functions#endwith)

[enum: (loop c (enum l) ...)](https://github.com/naver/lispe/wiki/5.2-Functions#enum)

[eq/neq: (eq e1 e2)](https://github.com/naver/lispe/wiki/5.2-Functions#eqneq-eq-e1-e2)

[eval](https://github.com/naver/lispe/wiki/5.2-Functions#eval)

[evaljs (JavaScript Interpreter, only available in LispE WASM)](https://github.com/naver/lispe/wiki/5.2-Functions#evaljs)

[explode: (explode string)](https://github.com/naver/lispe/wiki/5.2-Functions#explode-explode-chaine)

[extract: (extract e i1 (i2)), i2 is optional](https://github.com/naver/lispe/wiki/5.2-Functions#extract-extract-e-i1-i2-i2-is-optional)

[fappend: (append pathname data)](https://github.com/naver/lispe/wiki/5.2-Functions#fappend-fappend-pathname-data)

[fopen: (fopen pathname op)](https://github.com/naver/lispe/wiki/5.2-Functions#fopen-fopen-pathname-op)

[filterlist: (filterlist condition list)](https://github.com/naver/lispe/wiki/5.2-Functions#filterlist-filterlist-condition-list)

[find : (find e o pos)](https://github.com/naver/lispe/wiki/5.2-Functions#find-find-e-o-pos)

[findall : (findall chaine chaine pos)](https://github.com/naver/lispe/wiki/5.2-Functions#findall-findall-chaine-chaine-pos)

[flatten: (flatten l)](https://github.com/naver/lispe/wiki/5.2-Functions#flatten-flatten-l)

[flip: (flip (f x y))](https://github.com/naver/lispe/wiki/5.2-Functions#flip-flip-f-x-y)

[float: (float e)](https://github.com/naver/lispe/wiki/5.2-Functions#float-float-e)

[floats: (floats e)](https://github.com/naver/lispe/wiki/5.2-Functions#floats-floats-e)

[fclose: (fclose fe)](https://github.com/naver/lispe/wiki/5.2-Functions#fclose-fclose-fe)

[fgetchars: (fgetchars fe nb)](https://github.com/naver/lispe/wiki/5.2-Functions#fgetchars-fgetchars-fe-nb)

[fputchars: (fputchars fe str)](https://github.com/naver/lispe/wiki/5.2-Functions#fputchars-fputchar-fe-str)

[fseek: (fseek fe pos)](https://github.com/naver/lispe/wiki/5.2-Functions#fseek-fseek-fe-pos)

[fsize: (fsize fe)](https://github.com/naver/lispe/wiki/5.2-Functions#fsize-fsize-pathnamefe)

[ftell: (ftell fe)](https://github.com/naver/lispe/wiki/5.2-Functions#ftell-ftell-fe)

[fread: (fread pathname)](https://github.com/naver/lispe/wiki/5.2-Functions#fread-fread-pathname)

[fwrite: (fwrite pathname data)](https://github.com/naver/lispe/wiki/5.2-Functions#fwrite-fwrite-pathname-data)

[heap: (heap comparison v1 v2...)](https://github.com/naver/lispe/wiki/5.2-Functions#heap-heap-comparison-v1-v2-)

[if : (if (predicate) THEN ELSE)](https://github.com/naver/lispe/wiki/5.2-Functions#if-if-predicate-then-else)

[imaginary: imaginary part of a complex number](https://github.com/naver/lispe/wiki/5.2-Functions#imaginary)

[in : (in e o pos)](https://github.com/naver/lispe/wiki/5.2-Functions#in-in-e-o-pos)

[input](https://github.com/naver/lispe/wiki/5.2-Functions#input)

[integer : (integer e)](https://github.com/naver/lispe/wiki/5.2-Functions#integer-integer-e)

[integers : (integers e)](https://github.com/naver/lispe/wiki/5.2-Functions#integers-integers-e)

[insert : (insert l e idx)](https://github.com/naver/lispe/wiki/5.2-Functions#insert-insert-l-e-idx)

[join: (join l sep)](https://github.com/naver/lispe/wiki/5.2-Functions#join-join-l-sep)

[keys@: (keys@ dictionary)](https://github.com/naver/lispe/wiki/5.2-Functions#keys-keys-dict)

[label : (label lab exp)](https://github.com/naver/lispe/wiki/5.2-Functions#label-label-lab-exp)

[lambda : lambda function definition](https://github.com/naver/lispe/wiki/5.2-Functions#lambda-definition-of-a-lambda-function)

[last : (last e)](https://github.com/naver/lispe/wiki/5.2-Functions#last-last-e)

[let : (let ((v1 val1)..(vn valn)) i1..in)](https://github.com/naver/lispe/wiki/5.2-Functions#let-let--var1-value1--varn-valuen-i1in)

[link: (link str atom)](https://github.com/naver/lispe/wiki/5.2-Functions#link-link-str-atom)

[list : (list e1 e2 ..)](https://github.com/naver/lispe/wiki/5.2-Functions#list-list-e1-e2-)

[llist : (llist e1 e2 ..)](https://github.com/naver/lispe/wiki/5.2-Functions#llist-llist-e1-e2-)

[load : (load filename (namespace))](https://github.com/naver/lispe/wiki/5.2-Functions#load-load-nom_fichier)

[loadcode : (loadcode string (namespace))](https://github.com/naver/lispe/wiki/5.2-Functions#loadcode-loadcode-str-namespace)

[lock : mutex](https://github.com/naver/lispe/wiki/5.2-Functions#lock-lock-key-instructions)

[loop : (loop var liste instruction1 instruction2...)](https://github.com/naver/lispe/wiki/5.2-Functions#loop-loop-var-liste-instruction1-instruction2)

[loopcount: (loopcount nb instructions)](https://github.com/naver/lispe/wiki/5.2-Functions#loopcount-loopcount-nb-instruction1-instruction2)

[lloop (x1 x2 x3...) l1 l2 l3... instructions)](https://github.com/naver/lispe/wiki/5.2-Functions#lloop-x1-x2-x3-l1-l2-l3-instructions)

[mapcar : (mapcar function list)](https://github.com/naver/lispe/wiki/5.2-Functions#mapcar)

[mask : (mask Bools LTRUE LFALSE)](https://github.com/naver/lispe/wiki/5.2-Functions#mask-mask-boolean_list-list_if_true-list_if_false)

[mloop : (mloop (x1 x2 x3...) c1 c2 c3... instructions)](https://github.com/naver/lispe/wiki/5.2-Functions#mloop--mloop-x1-x2-x3-c1-c2-c3-instructions)

[maplist : (maplist function list)](https://github.com/naver/lispe/wiki/5.2-Functions#maplist)

[mark: (mark l B) marks lists for controlling infinite loops](https://github.com/naver/lispe/wiki/5.2-Functions#mark)

[maybe: (maybe c)](https://github.com/naver/lispe/wiki/5.2-Functions#maybe)

[max : (max a1 a2 a3) / (max '(e1 e2 e3))](https://github.com/naver/lispe/wiki/5.2-Functions#max-max-a1-a2-a3--max-e1-e2-e3)

[min : (min a1 a2 a3) / (min '(e1 e2 e3))](https://github.com/naver/lispe/wiki/5.2-Functions#min-min-a1-a2-a3--min-e1-e2-e3)

[minmax : (minmax a1 a2 a3) / (minmax '(e1 e2 e3))](https://github.com/naver/lispe/wiki/5.2-Functions#minmax-min-a1-a2-a3--minmax-e1-e2-e3)

[ncheck: (ncheck CONDITION ELSE I1 I2..)](https://github.com/naver/lispe/wiki/5.2-Functions#ncheck-ncheck-condition-else_i-i1in)

[nconc: (nconc l1 l2...)](https://github.com/naver/lispe/wiki/5.2-Functions#nconc-nconc-l1-l2-l3x)

[nconcn: (nconcn l1 l2...)](https://github.com/naver/lispe/wiki/5.2-Functions#nconcn-nconcn-l1-l2-l3x)

[not : (not e)](https://github.com/naver/lispe/wiki/5.2-Functions#not-not-e)

[nth : (nth l i)](https://github.com/naver/lispe/wiki/5.2-Functions#nth)

[nullp : check if the argument is nil](https://github.com/naver/lispe/wiki/5.2-Functions#nullp-test-if-the-argument-is-nil)

[number : (number e)](https://github.com/naver/lispe/wiki/5.2-Functions#number-number-e)

[numberp : check if the argument is a number](https://github.com/naver/lispe/wiki/5.2-Functions#numberp-check-if-the-argument-is-a-number)

[numbers : (numbers e)](https://github.com/naver/lispe/wiki/5.2-Functions#numbers-numbers-e)

[or : or Boolean](https://github.com/naver/lispe/wiki/5.2-Functions#or-or-boolean)

[over: (over 'function lst)](https://github.com/naver/lispe/wiki/5.2-Functions#over-over-function-list)

[pipe : (pipe)](https://github.com/naver/lispe/wiki/5.2-Functions#pipe-pipe)

[pop : (pop e cle)](https://github.com/naver/lispe/wiki/5.2-Functions#pop-pop-e-cle)

[popfirst : (popfirst e)](https://github.com/naver/lispe/wiki/5.2-Functions#popfirst-popfirst-e)

[poplast : (poplast e)](https://github.com/naver/lispe/wiki/5.2-Functions#poplast-poplast-e)

[prettify : (prettify l)](https://github.com/naver/lispe/wiki/5.2-Functions#prettify-prettify-l)

[print : (print e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#print-print-e1-e2--en)

[println : (println e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#println-println-e1-e2--en)

[printerr : (printerr e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#printerr-printerr-e1-e2--en)

[printerrln : (printerrln e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#printerrln-printerrln-e1-e2--en)

[push : (push l a)](https://github.com/naver/lispe/wiki/5.2-Functions#push-push-l-a)

[pushfirst : (pushfirst l a)](https://github.com/naver/lispe/wiki/5.2-Functions#pushfirst-pushfirst-l-a)

[pushlast : (pushlast l a)](https://github.com/naver/lispe/wiki/5.2-Functions#pushlast-pushlast-l-a)

[pushtrue : (pushtrue l a)](https://github.com/naver/lispe/wiki/5.2-Functions#pushtrue-pushtrue-l-a)

[quote : (quote arg)](https://github.com/naver/lispe/wiki/5.2-Functions#quote-quote-arg)

[range : (range initial limit step)](https://github.com/naver/lispe/wiki/5.2-Functions#range-range-initial-limit-step)

[rangein : (rangein initial limit step)](https://github.com/naver/lispe/wiki/5.2-Functions#rangein-rangein-initial-limit-step)

[real: real part of a complex number](https://github.com/naver/lispe/wiki/5.2-Functions#real)

[replaceall : (replaceall object search replace)](https://github.com/naver/lispe/wiki/5.2-Functions#replaceall-replaceall-object-search-replace)

[resetmark: resets marks for controlling infinite loops](https://github.com/naver/lispe/wiki/5.2-Functions#resetmark)

[return : (return a)](https://github.com/naver/lispe/wiki/5.2-Functions#return-return-a)

[reverse : (reverse l local)](https://github.com/naver/lispe/wiki/5.2-Functions#reverse-reverse-l-local)

[rfind : (find chaine subch)](https://github.com/naver/lispe/wiki/5.2-Functions#rfind-find-chaine-subch)

[rotate : (rotate x nb)](https://github.com/naver/lispe/wiki/5.2-Functions#rotate-rotate-x-booleannb)

[scanlist : (scanlist action let)](https://github.com/naver/lispe/wiki/5.2-Functions#scanlist-scanlist-action-lst)

[self : (self e1 e2..)](https://github.com/naver/lispe/wiki/5.2-Functions#self-self-e1-e2)

[select: (select c1 c2 c3)](https://github.com/naver/lispe/wiki/5.2-Functions#select-select-c1-c2-c3)

[set: _set, sets, seti, setn_](https://github.com/naver/lispe/wiki/5.2-Functions#set-set-sets-setn-seti)

[setrange : modify container between position b e](https://github.com/naver/lispe/wiki/5.2-Functions#setrange-setrange-container-beg-end-value)

[set@ : modify container at positions k1...kn](https://github.com/naver/lispe/wiki/5.2-Functions#set-set-container-k1-k2-k3kn-value)

[set@@ : same as _setrange_](https://github.com/naver/lispe/wiki/5.2-Functions#set-set-container-beg-end-value)

[set@@@ : same as _setshape_](https://github.com/naver/lispe/wiki/5.2-Functions#setshape-setshape-container-shape-k1-k2-k3kn-value)

[setshape : (setshape container shape k1...kn value)](https://github.com/naver/lispe/wiki/5.2-Functions#setshape-setshape-container-shape-k1-k2-k3kn-value)

[setg : (setg label valeur)](https://github.com/naver/lispe/wiki/5.2-Functions#setg-setg-label-valeur)

[setq : (setq label value)](https://github.com/naver/lispe/wiki/5.2-Functions#setq-setq-label-valeur)

[seth : (seth label value)](https://github.com/naver/lispe/wiki/5.2-Functions#seth-set-a-value-in-the-common-thread-space)

[shift: (shift op lst (nb))](https://github.com/naver/lispe/wiki/5.2-Functions#shift-shift-op-lst-nb)

[short: (short e)](https://github.com/naver/lispe/wiki/5.2-Functions#short-short-e)

[shorts: (shorts e)](https://github.com/naver/lispe/wiki/5.2-Functions#shorts-shorts-e)

[sign : (sign e)](https://github.com/naver/lispe/wiki/5.2-Functions#sign-sign-e)

[signp : (signp e)](https://github.com/naver/lispe/wiki/5.2-Functions#signp-signp-e)

[size : (size e)](https://github.com/naver/lispe/wiki/5.2-Functions#size-size-e)

[sleep: (sleep tm)](https://github.com/naver/lispe/wiki/5.2-Functions#sleep-sleep-tm)

[slice list size](https://github.com/naver/lispe/wiki/5.2-Functions#slice-slice-lst-size)

[sort : (sort a list)](https://github.com/naver/lispe/wiki/5.2-Functions#sort-sort-comparator-list)

[space : (call functions defined in a space)](https://github.com/naver/lispe/wiki/5.2-Functions#space-space-name-)

[startwith: (startwith str fnd)](https://github.com/naver/lispe/wiki/5.2-Functions#startwith)

[string : (string e)](https://github.com/naver/lispe/wiki/5.2-Functions#string-string-e)

[stringp : (stringp e)](https://github.com/naver/lispe/wiki/5.2-Functions#stringp-stringp-e)

[strings : (strings e)](https://github.com/naver/lispe/wiki/5.2-Functions#strings-strings-e)

[swap : (swap l p1 (p2))](https://github.com/naver/lispe/wiki/5.2-Functions#swap--swap-lst-p1-p2)

[switch](https://github.com/naver/lispe/wiki/5.2-Functions#switch-switch-v-c0-codes-c1-codes-true-final_action)

[takelist: (takelist condition list)](https://github.com/naver/lispe/wiki/5.2-Functions#takelist-takelist-condition-list)

[takenb: (takenb nb lst)](https://github.com/naver/lispe/wiki/5.2-Functions#takenb-takenb-nb-lst-beginning-true)

[tally: (tally m)](https://github.com/naver/lispe/wiki/5.2-Functions#tally)

[threadclear : clear protected list for threads](https://github.com/naver/lispe/wiki/5.2-Functions#threadclear-threadclear-namespace)

[threadretrieve : protected list for threads](https://github.com/naver/lispe/wiki/5.2-Functions#threadretrieve-threadretrieve-namespace)

[threadstore : (threadstore namespace e)](https://github.com/naver/lispe/wiki/5.2-Functions#threadstore-threadstore-namespace-e)

[threadspace : (threadspace...)](https://github.com/naver/lispe/wiki/5.2-Functions#threadspace)

[to_list: (to_list object)](https://github.com/naver/lispe/wiki/5.2-Functions#to_list-to_list-object)

[to_llist: (to_llist object)](https://github.com/naver/lispe/wiki/5.2-Functions#to_llist-to_llist-object)

[to_tensor: (to_tensor object)](https://github.com/naver/lispe/wiki/5.2-Functions#to_tensor)

[trace : (trace bool)](https://github.com/naver/lispe/wiki/5.2-Functions#trace-trace-bool)

[tree: (tree k v k v kv)](https://github.com/naver/lispe/wiki/5.2-Functions#tree-dictionary-indexed-on-sorted-strings)

[treei: (treei k v k v kv)](https://github.com/naver/lispe/wiki/5.2-Functions#treei-dictionary-indexed-on-sorted-integers)

[treen: (treen k v k v kv)](https://github.com/naver/lispe/wiki/5.2-Functions#treen-dictionary-indexed-on-sorted-numbers)

[trigger: (trigger key)](https://github.com/naver/lispe/wiki/5.2-Functions#trigger-trigger-key)

[type : (type e)](https://github.com/naver/lispe/wiki/5.2-Functions#type-type-e)

[unique: (unique lst)](https://github.com/naver/lispe/wiki/5.2-Functions#unique-unique-lst)

[use : (use bib)](https://github.com/naver/lispe/wiki/5.2-Functions#use-use-bib)

[uuid : Universally Unique Identifier](https://github.com/naver/lispe/wiki/5.2-Functions#uuid-universally-unique-identifier)

[values@: (values@ dictionary)](https://github.com/naver/lispe/wiki/5.2-Functions#values-values-dict)

[wait : wait for threads to end](https://github.com/naver/lispe/wiki/5.2-Functions#wait-wait-for-threads-to-end)

[waiton: (waiton key)](https://github.com/naver/lispe/wiki/5.2-Functions#waiton-waiton-key)

[while : (while (condition) instruction1 instruction2 ...)](https://github.com/naver/lispe/wiki/5.2-Functions#while-while-condition-instruction1-instruction2-)

[whilein : (whilein var lst condition instruction1 instruction2 ...)](https://github.com/naver/lispe/wiki/5.2-Functions#whilein-whilein-var-lst-condition-instruction1-instruction2-)

[xor : Exclusive Boolean or](https://github.com/naver/lispe/wiki/5.2-Functions#xor-or-boolean-exclusive)

[zerop : returns true if value is zero](https://github.com/naver/lispe/wiki/5.2-Functions#zerop-checks-if-a-value-is-zero)

# Haskell Functions

[Composition](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#functions-inspired-by-haskell)

[map : (map op list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#map-map-op-list)

[filter : (filter condition list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#filter-filter-condition-list)

[drop : (drop nb list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#drop-drop-nb-list)

[dropwhile : (dropwhile condition list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#dropwhile-dropwhile-condition-list)

[take : (take nb list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#take-take-nb-list)

[replicate : (replicate nb value)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#replicate-replicate-nb-value)

[repeat : (repeat nb)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#repeat-repeat-value)

[cycle : (cycle list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#cycle-cycle-list)

[takewhile : (takewhile condition liste)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#takewhile-takewhile-condition-list)

[irange: (irange initial increment)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#irange-irange-initial-increment)

[foldl : (foldl op list initial)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#foldl-foldl-op-initial-list)

[foldl1 : (foldl1 op list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#foldl1-foldl1-op-list)

[foldr : (foldr op list initial)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#foldr-foldr-op-initial-list)

[foldr1 : (foldr1 op list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#foldr1-foldr1-op-list)

[scanl : (scanl op liste initial)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#scanl-scanl-op-initial-list)

[scanl1 : (scanl1 op list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#scanl1-scanl1-op-list)

[scanr : (scanr op list initial)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#scanr-scanr-op-initial-list)

[scanr1 : (scanr1 op list)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#scanr1-scanr1-op-list)

[zip : (zip l1 l2 l3...)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#zip-zip-l1-l2-l3)

[zipwith : (zipwith op l1 l2 l3...)](https://github.com/naver/lispe/wiki/5.4-A-la-Haskell#zipwith-zipwith-op-l1-l2-l3)

# APL Functions

[backreduce](https://github.com/naver/lispe/wiki/5.3-A-la-APL#backreduce--or--)

[backscan](https://github.com/naver/lispe/wiki/5.3-A-la-APL#backscan--or--)

[concatenate](https://github.com/naver/lispe/wiki/5.3-A-la-APL#--concatenate-operator)

[determinant of a matrix](https://github.com/naver/lispe/wiki/5.3-A-la-APL#determinant-m)

[inner product](https://github.com/naver/lispe/wiki/5.3-A-la-APL#-inner-product)

[invert/solve](https://github.com/naver/lispe/wiki/5.3-A-la-APL#-invert-m-solve-w-y)

[iota](https://github.com/naver/lispe/wiki/5.3-A-la-APL#iota-iota0--0-list-of-consecutive-numerical-values)

[irank: (irank m D1 D2...)](https://github.com/naver/lispe/wiki/5.3-A-la-APL#irank-d1-d2)

[ludcmp](https://github.com/naver/lispe/wiki/5.3-A-la-APL#ludcmp-m)

[lubksb](https://github.com/naver/lispe/wiki/5.3-A-la-APL#lubksb-m-idx-y)

[member](https://github.com/naver/lispe/wiki/5.3-A-la-APL#-member-m-values)

[outer product](https://github.com/naver/lispe/wiki/5.3-A-la-APL#--outer-product)

[rank: (rank m D1 D2...)](https://github.com/naver/lispe/wiki/5.3-A-la-APL#-rank-m-d1-d2)

[reduce: (reduce op lst)](https://github.com/naver/lispe/wiki/5.3-A-la-APL#reduce-)

[rho](https://github.com/naver/lispe/wiki/5.3-A-la-APL#rho--size)

[scan: (scan op lst)](https://github.com/naver/lispe/wiki/5.3-A-la-APL#scan-)

[transpose: (transpose m)](https://github.com/naver/lispe/wiki/5.3-A-la-APL#transpose-)


Description of these operators in [_APL_](https://github.com/naver/lispe/wiki/5.3-A-la-APL#operators-à-la-apl)
