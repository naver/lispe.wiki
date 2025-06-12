# Functions

Here is the list of functions available in _lispe_:

[@ : get value from a container at positions k1..kn](https://github.com/naver/lispe/wiki/5.2-Functions#--container-k1-k2-k3kn)

[@@: (@@ e i1 (i2)), i2 is optional](https://github.com/naver/lispe/wiki/5.2-Functions#extract-extract-e-i1-i2-i2-is-optional)

[@@@: (@@@ list shape k1...kn)](https://github.com/naver/lispe/wiki/5.2-Functions#atshape-atshape-container-shape-k1-k2-k3kn)

[acos (val) calculates the arc cosine](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[acosh (val) calculates the hyperbolic arc cosine](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[alphap (str) Checks if the string contains only alphabetic characters](https://github.com/naver/lispe/wiki/5.8-Strings)

[and: (and cond1 cond2 cond3)](https://github.com/naver/lispe/wiki/5.2-Functions#and-and-cond1-cond2-cond3)

[andvalue: (andvalue cond1 cond2 value)](https://github.com/naver/lispe/wiki/5.2-Functions#andvalue-andvalue-cond1-cond2-value)

[apply: (apply fonc a1 a2...)](https://github.com/naver/lispe/wiki/5.2-Functions#apply-apply-fonc-a1-a2)

[asin (val) calculates the sine arc](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[asinh (val) calculates the hyperbolic sine arc](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[at: (see @)](https://github.com/naver/lispe/wiki/5.2-Functions#at-at-container-k1-k2-k3kn)

[atan (val) calculates the tangent arc](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[atanh (val) calculates the hyperbolic arc tangent](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[atomp: (atomp e)](https://github.com/naver/lispe/wiki/5.2-Functions#atomp-atomp-e)

[atoms: (atoms)](https://github.com/naver/lispe/wiki/5.2-Functions#atoms-atoms)

[atshape: (extracts values in a flat list according to a shape)](https://github.com/naver/lispe/wiki/5.2-Functions#atshape-atshape-container-shape-k1-k2-k3kn)

[bappend: (bappend pathname list_of_shorts)](https://github.com/naver/lispe/wiki/5.2-Functions#bappend)

[bernoulli_distribution (nb (alpha 0.5)) Bernoulli distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[binomial_distribution (nb (alpha 1) (beta 0.5)) binomial distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[block](https://github.com/naver/lispe/wiki/5.2-Functions#block)

[bodies: (bodies name)](https://github.com/naver/lispe/wiki/5.2-Functions#bodies-bodies-name)

[bread: (bread pathname)](https://github.com/naver/lispe/wiki/5.2-Functions#bread)

[bwrite: (bwrite pathname list_of_shorts)](https://github.com/naver/lispe/wiki/5.2-Functions#bwrite)

[bytes: (bytes string)](https://github.com/naver/lispe/wiki/5.2-Functions#bytes)

[car, cdr, cadr...](https://github.com/naver/lispe/wiki/5.2-Functions#car-cdr-cadr-caadr)

[catch](https://github.com/naver/lispe/wiki/5.2-Functions#catch)

[cauchy_distribution (nb (alpha 0) (beta 1)) Cauchy distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[cbrt (val) calculates the cubic root](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[check : (check CONDITION I1..In)](https://github.com/naver/lispe/wiki/5.2-Functions#check-check-condition-i1in)

[chi_squared_distribution (nb alpha) Chi-squared distribution ](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[chr (nb) Returns the Unicode character corresponding to the code 'nb'](https://github.com/naver/lispe/wiki/5.8-Strings)

[chrono) : creates a chrono objec](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[clone: clone structure](https://github.com/naver/lispe/wiki/5.2-Functions#clone-struct)

[command (cmd) Executes a system command and returns the result as a list](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[complex: complex numbers](https://github.com/naver/lispe/wiki/5.2-Functions#complex)

[cond: (cond (cond1 instructions)...)](https://github.com/naver/lispe/wiki/5.2-Functions#cond-cond-cond1-action1-cond2-action2true-final_action)

[cons: (cons e l)](https://github.com/naver/lispe/wiki/5.2-Functions#cons-cons-e-l)

[consb: (consb l e)](https://github.com/naver/lispe/wiki/5.2-Functions#consb-consb-l-e)

[consonantp (str) Checks if the string only contains consonants](https://github.com/naver/lispe/wiki/5.8-Strings)

[consp: (consp e)](https://github.com/naver/lispe/wiki/5.2-Functions#consp-consp-e)

[containerkeys : (containerkeys dict)](https://github.com/naver/lispe/wiki/5.2-Functions#containerkeys-containerkeys-dict)

[containervalues : (containervalues dict)](https://github.com/naver/lispe/wiki/5.2-Functions#containervalues-containervalues-dict)

[convert_in_base "100100" 2 true) ; yields 36, in this case the initial value is in base ](https://github.com/naver/lispe/wiki/5.8-Strings)

[convert_in_base 36 2) ; yields 10010](https://github.com/naver/lispe/wiki/5.8-Strings)

[convert_in_base value base (convert_from](https://github.com/naver/lispe/wiki/5.8-Strings)

[cos (val) calculates the cosine](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[cosh (val) calculates the hyperbolic cosine](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[cosine (val1 val2) computes the cosine similarity between val1 and val2, both should be either floats or numbers and have the same size](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[count object sub pos](https://github.com/naver/lispe/wiki/5.2-Functions#count-count-o-u-pos)

[curl () Create a 'curl' object](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_execute (crl (filename)) Execution with storage in a file](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_options (crl str data) Initialisation of an option](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_passwrd (crl user pswd) Username and password](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_proxy (crl str) Setting a proxy](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_set_function (crl function data) set a callback function with some data](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_set_headers (crl data)) set the header values for option CURLOPT_HTTPHEADER](https://github.com/naver/lispe/wiki/5.16-cURL-Library)

[curl_url (crl str (filename)) Loading an URL](https://github.com/naver/lispe/wiki/5.16-cURL-Library))

[cutlist list size](https://github.com/naver/lispe/wiki/5.2-Functions#cutlist-cutlist-lst-size)

[cyclicp: (cyclicp e)](https://github.com/naver/lispe/wiki/5.2-Functions#cyclicp-cyclicp-e)

[data: (data D1 D2 ..)](https://github.com/naver/lispe/wiki/5.2-Functions#data-define-data-structures)

[date) Initializes a 'date' object](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[day (date (d -1)) day(int d): returns the day (d = -1) or changes it](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[deaccentuate (str) Replaces accented letters with their non-accented form](https://github.com/naver/lispe/wiki/5.8-Strings)

[deflib: Internal use of the interpreter](https://github.com/naver/lispe/wiki/5.2-Functions#deflib-internal-interpreter-use)

[defmacro](https://github.com/naver/lispe/wiki/5.2-Functions#defmacro)

[defpat: pattern function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defpat-defpat-label-param1-param2-code)

[defpred: predicate pattern function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defpred-defpred-label-param1-param2-code)

[defprol: à la Prolog pattern function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defprol-defprol-label-param1-param2-code)

[defspace: defines a space](https://github.com/naver/lispe/wiki/5.2-Functions#defspace-defspace-name-)

[defun: Function definition](https://github.com/naver/lispe/wiki/5.2-Functions#defun-defun-label-param1-param2-code)

[degree (val) converts from radian into degree](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[dethread: Launching a thread](https://github.com/naver/lispe/wiki/5.2-Functions#dethread-dethread-label-param1-param2-code)

[dictionary: creates a dictionary indexes on strings](https://github.com/naver/lispe/wiki/5.2-Functions#dictionary-dictionary-indexed-on-strings)

[dictionaryi: creates a dictionary indexes on integers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionaryi-dictionary-indexed-on-integers)

[dictionaryn: creates a dictionary indexes on numbers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionaryn-dictionary-indexed-on-numbers)

[dictionarytree: creates a dictionary ordered on strings](https://github.com/naver/lispe/wiki/5.2-Functions#dictionarytree-dictionary-indexed-on-sorted-strings)

[dictionarytreei: creates a dictionary ordered on integers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionarytreei-dictionary-indexed-on-sorted-integers)

[dictionarytreen: creates a dictionary ordered on numbers](https://github.com/naver/lispe/wiki/5.2-Functions#dictionarytreen-dictionary-indexed-on-sorted-numbers)

[discrete_distribution (nb list) Discrete distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[digitp (str) Checks if the string contains only digits](https://github.com/naver/lispe/wiki/5.8-Strings)

[droplist: (droplist condition list)](https://github.com/naver/lispe/wiki/5.2-Functions#droplist-droplist-condition-list)

[editdistance str strbis Computes the edit distance between 'str' and 'strbis'](https://github.com/naver/lispe/wiki/5.8-Strings)

[emptyp](https://github.com/naver/lispe/wiki/5.2-Functions#emptyp-checks-if-a-list-is-empty)

[endwith: (endwith str fnd)](https://github.com/naver/lispe/wiki/5.2-Functions#endwith)

[enum: (loop c (enum l) ...)](https://github.com/naver/lispe/wiki/5.2-Functions#enum)

[eq/neq: (eq e1 e2)](https://github.com/naver/lispe/wiki/5.2-Functions#eqneq-eq-e1-e2)

[erf (val) calculates the error function](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[erfc (val) calculates the complementary error function](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[eval](https://github.com/naver/lispe/wiki/5.2-Functions#eval)

[evaljs (JavaScript Interpreter, only available in LispE WASM)](https://github.com/naver/lispe/wiki/5.2-Functions#evaljs)

[exp (val) returns e high to the requested power](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[exp2 (val) returns 2 high to the requested power](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[explode: (explode string)](https://github.com/naver/lispe/wiki/5.2-Functions#explode-explode-chaine)

[expm1 (val) returns high e to the requested power minus 1](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[exponential_distribution (nb alpha) Exponential distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[extract: (extract e i1 (i2)), i2 is optional](https://github.com/naver/lispe/wiki/5.2-Functions#extract-extract-e-i1-i2-i2-is-optional)

[extreme_value_distribution (nb (alpha 0) (beta 1)) Extreme Value distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[f_ frm) ; "frm" is a string where variables can be inserted into {..} sections as in Python f".."](https://github.com/naver/lispe/wiki/5.8-Strings)

[fabs (val) calculates the absolute value of a float](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[fappend: (append pathname data)](https://github.com/naver/lispe/wiki/5.2-Functions#fappend-fappend-pathname-data)

[fclose: (fclose fe)](https://github.com/naver/lispe/wiki/5.2-Functions#fclose-fclose-fe)

[fgetchars: (fgetchars fe nb)](https://github.com/naver/lispe/wiki/5.2-Functions#fgetchars-fgetchars-fe-nb)

[file (path (mode (quote r))) Open a file with 'pathname' and action == 'r|'w|'a](https://github.com/naver/lispe/wiki/5.7-Files)

[file_close (stream) Close a file](https://github.com/naver/lispe/wiki/5.7-Files)

[file_eof (stream) Check if a file reached 'end of file'](https://github.com/naver/lispe/wiki/5.7-Files)

[file_getchar (stream) Read one UTF8 character at a time](https://github.com/naver/lispe/wiki/5.7-Files)

[file_getstruct (stream o c) Read an embedded structure in the file that starts at openning character 'o' and stops at closing character 'c'). It returns 'nil' when no more structure has been found](https://github.com/naver/lispe/wiki/5.7-Files)

[file_read (stream (nb -1)) Read the whole file at once or nb characters](https://github.com/naver/lispe/wiki/5.7-Files)

[file_readline (stream) Read one line from the file](https://github.com/naver/lispe/wiki/5.7-Files)

[file_readlist (stream) Read the whole file and store each line in a list](https://github.com/naver/lispe/wiki/5.7-Files)

[file_seek (stream nb (offset 0)) Positions the head at nb. offset are: 0 (from beginning), 1 (from current position) or 2 (end)](https://github.com/naver/lispe/wiki/5.7-Files)

[file_tell (stream) Returns the current position in the stream](https://github.com/naver/lispe/wiki/5.7-Files)

[file_write (stream str) Write a string to a file](https://github.com/naver/lispe/wiki/5.7-Files)

[fileinfo (path) Returns information about a file](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[fill c nb Returns a string, which contains the string 'c' 'nb' times](https://github.com/naver/lispe/wiki/5.8-Strings)

[filterlist: (filterlist condition list)](https://github.com/naver/lispe/wiki/5.2-Functions#filterlist-filterlist-condition-list)

[find : (find e o pos)](https://github.com/naver/lispe/wiki/5.2-Functions#find-find-e-o-pos)

[findall : (findall chaine chaine pos)](https://github.com/naver/lispe/wiki/5.2-Functions#findall-findall-chaine-chaine-pos)

[fish_distribution (nb (alpha 1)) Fish_distribution (alpha = 1)](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[fisher_distribution (nb (alpha 1) (beta 1)) Fisher F-distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[flatten: (flatten l)](https://github.com/naver/lispe/wiki/5.2-Functions#flatten-flatten-l)

[flip: (flip (f x y))](https://github.com/naver/lispe/wiki/5.2-Functions#flip-flip-f-x-y)

[float: (float e)](https://github.com/naver/lispe/wiki/5.2-Functions#float-float-e)

[floats: (floats e)](https://github.com/naver/lispe/wiki/5.2-Functions#floats-floats-e)

[floor (val) returns the nearest lower integer](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[fopen: (fopen pathname op)](https://github.com/naver/lispe/wiki/5.2-Functions#fopen-fopen-pathname-op)

[format str e1 e2 ... e9) str must contains variables of the form: %I where 1 <= i <= 9, which will be replaced with their corresponding element.](https://github.com/naver/lispe/wiki/5.8-Strings)

[fputchars: (fputchars fe str)](https://github.com/naver/lispe/wiki/5.2-Functions#fputchars-fputchar-fe-str)

[fread: (fread pathname)](https://github.com/naver/lispe/wiki/5.2-Functions#fread-fread-pathname)

[fseek: (fseek fe pos)](https://github.com/naver/lispe/wiki/5.2-Functions#fseek-fseek-fe-pos)

[fsize: (fsize fe)](https://github.com/naver/lispe/wiki/5.2-Functions#fsize-fsize-pathnamefe)

[ftell: (ftell fe)](https://github.com/naver/lispe/wiki/5.2-Functions#ftell-ftell-fe)

[fwrite: (fwrite pathname data)](https://github.com/naver/lispe/wiki/5.2-Functions#fwrite-fwrite-pathname-data)

[gamma_distribution (nb alpha beta) Gamma distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[gcd v1 v2) Greater Common Diviso](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[geometric_distribution (nb (alpha 0.5)) Geometric_distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[get_tokenizer_operators (rules), "%o" is associated with a set of operators](https://github.com/naver/lispe/wiki/5.8-Strings)

[get_tokenizer_rules (rules), returns a vector of all rules in memory](https://github.com/naver/lispe/wiki/5.8-Strings)

[getenv (name) Retrieves the value of an environment variable](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[getstruct (str o c (pos)) Read an embedded structure in a string that starts at openning character 'o' and stops at closing character, from position 'pos'](https://github.com/naver/lispe/wiki/5.8-Strings)

[hcf v1 v2) Higher Common Facto](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[heap: (heap comparison v1 v2...)](https://github.com/naver/lispe/wiki/5.2-Functions#heap-heap-comparison-v1-v2-)

[hour (date (d -1)) hour(int d): returns the time (d = -1) or changes it](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[iabs (val) calculates the absolute value of an integer](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[if : (if (predicate) THEN ELSE)](https://github.com/naver/lispe/wiki/5.2-Functions#if-if-predicate-then-else)

[imaginary: imaginary part of a complex number](https://github.com/naver/lispe/wiki/5.2-Functions#imaginary)

[in : (in e o pos)](https://github.com/naver/lispe/wiki/5.2-Functions#in-in-e-o-pos)

[input](https://github.com/naver/lispe/wiki/5.2-Functions#input)

[insert : (insert l e idx)](https://github.com/naver/lispe/wiki/5.2-Functions#insert-insert-l-e-idx)

[integer : (integer e)](https://github.com/naver/lispe/wiki/5.2-Functions#integer-integer-e)

[integers : (integers e)](https://github.com/naver/lispe/wiki/5.2-Functions#integers-integers-e)

[isdirectory (path) checks if 'path' is a directory](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[join: (join l sep)](https://github.com/naver/lispe/wiki/5.2-Functions#join-join-l-sep)

[json (element) Returns the element as a JSON string](https://github.com/naver/lispe/wiki/5.8-Strings)

[json_parse (str) Compile a JSON string](https://github.com/naver/lispe/wiki/5.8-Strings)

[json_read (filename) Reads a JSON file](https://github.com/naver/lispe/wiki/5.8-Strings)

[keys@: (keys@ dictionary)](https://github.com/naver/lispe/wiki/5.2-Functions#keys-keys-dict)

[label : (label lab exp)](https://github.com/naver/lispe/wiki/5.2-Functions#label-label-lab-exp)

[lambda : lambda function definition](https://github.com/naver/lispe/wiki/5.2-Functions#lambda-definition-of-a-lambda-function)

[last : (last e)](https://github.com/naver/lispe/wiki/5.2-Functions#last-last-e)

[left (str nb) Returns the 'n' characters on the left](https://github.com/naver/lispe/wiki/5.8-Strings)

[let : (let ((v1 val1)..(vn valn)) i1..in)](https://github.com/naver/lispe/wiki/5.2-Functions#let-let--var1-value1--varn-valuen-i1in)

[lgamma (val) calculates the natural logarithm of the absolute value of the gamma function](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[link: (link str atom)](https://github.com/naver/lispe/wiki/5.2-Functions#link-link-str-atom)

[list : (list e1 e2 ..)](https://github.com/naver/lispe/wiki/5.2-Functions#list-list-e1-e2-)

[llist : (llist e1 e2 ..)](https://github.com/naver/lispe/wiki/5.2-Functions#llist-llist-e1-e2-)

[lloop (x1 x2 x3...) l1 l2 l3... instructions)](https://github.com/naver/lispe/wiki/5.2-Functions#lloop-x1-x2-x3-l1-l2-l3-instructions)

[load : (load filename (namespace))](https://github.com/naver/lispe/wiki/5.2-Functions#load-load-nom_fichier)

[loadcode : (loadcode string (namespace))](https://github.com/naver/lispe/wiki/5.2-Functions#loadcode-loadcode-str-namespace)

[lock : mutex](https://github.com/naver/lispe/wiki/5.2-Functions#lock-lock-key-instructions)

[log (val) calculates the natural logarithm (in base e)](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[log10 (val) calculates the logarithmic decimal (base 10)](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[log1p (val) calculates the natural logarithm (in base e) of 1 plus the given number](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[log2 (val) calculates the binary logarithm (base 2)](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[logb (val) extracts the exponent of a number](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[lognormal_distribution (nb (alpha 0) (beta 1)) Lognormal_distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[loop : (loop var liste instruction1 instruction2...)](https://github.com/naver/lispe/wiki/5.2-Functions#loop-loop-var-liste-instruction1-instruction2)

[loopcount: (loopcount nb instructions)](https://github.com/naver/lispe/wiki/5.2-Functions#loopcount-loopcount-nb-instruction1-instruction2)

[lower (str) puts in lower case](https://github.com/naver/lispe/wiki/5.8-Strings)

[lowerp (str) Checks if the string is only lowercase](https://github.com/naver/lispe/wiki/5.8-Strings)

[ls (path) returns the contents of a directory](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[mapcar : (mapcar function list)](https://github.com/naver/lispe/wiki/5.2-Functions#mapcar)

[maplist : (maplist function list)](https://github.com/naver/lispe/wiki/5.2-Functions#maplist)

[mark: (mark l B) marks lists for controlling infinite loops](https://github.com/naver/lispe/wiki/5.2-Functions#mark)

[mask : (mask Bools LTRUE LFALSE)](https://github.com/naver/lispe/wiki/5.2-Functions#mask-mask-boolean_list-list_if_true-list_if_false)

[max : (max a1 a2 a3) / (max '(e1 e2 e3))](https://github.com/naver/lispe/wiki/5.2-Functions#max-max-a1-a2-a3--max-e1-e2-e3)

[maybe: (maybe c)](https://github.com/naver/lispe/wiki/5.2-Functions#maybe)

[middle (str pos nb) Returns the 'n' characters from the 'p' position](https://github.com/naver/lispe/wiki/5.8-Strings)

[min : (min a1 a2 a3) / (min '(e1 e2 e3))](https://github.com/naver/lispe/wiki/5.2-Functions#min-min-a1-a2-a3--min-e1-e2-e3)

[minmax : (minmax a1 a2 a3) / (minmax '(e1 e2 e3))](https://github.com/naver/lispe/wiki/5.2-Functions#minmax-min-a1-a2-a3--minmax-e1-e2-e3)

[minute (date (d -1)) minute(int d): returns the minute (d = -1) or changes it](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[mloop : (mloop (x1 x2 x3...) c1 c2 c3... instructions)](https://github.com/naver/lispe/wiki/5.2-Functions#mloop--mloop-x1-x2-x3-c1-c2-c3-instructions)

[month (date (d -1)) month(int d): returns the month (d = -1) or modifies it](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[ncheck: (ncheck CONDITION ELSE I1 I2..)](https://github.com/naver/lispe/wiki/5.2-Functions#ncheck-ncheck-condition-else_i-i1in)

[nconc: (nconc l1 l2...)](https://github.com/naver/lispe/wiki/5.2-Functions#nconc-nconc-l1-l2-l3x)

[nconcn: (nconcn l1 l2...)](https://github.com/naver/lispe/wiki/5.2-Functions#nconcn-nconcn-l1-l2-l3x)

[nearbyint (val) returns the nearest integer using the current rounding method](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[negative_binomial_distribution (nb (alpha 1) (beta 0.5)) Negative binomial distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[ngrams (str nb)) Builds a lists of ngrams of size n](https://github.com/naver/lispe/wiki/5.8-Strings)

[normal_distribution (nb (alpha 0) (beta 1)) Normal distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[not : (not e)](https://github.com/naver/lispe/wiki/5.2-Functions#not-not-e)

[nth : (nth l i)](https://github.com/naver/lispe/wiki/5.2-Functions#nth)

[nullp : check if the argument is nil](https://github.com/naver/lispe/wiki/5.2-Functions#nullp-test-if-the-argument-is-nil)

[number : (number e)](https://github.com/naver/lispe/wiki/5.2-Functions#number-number-e)

[numberp : check if the argument is a number](https://github.com/naver/lispe/wiki/5.2-Functions#numberp-check-if-the-argument-is-a-number)

[numbers : (numbers e)](https://github.com/naver/lispe/wiki/5.2-Functions#numbers-numbers-e)

[ontology (name) Creates an ontology](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_absurd (h) Returns the '_absurd' concept for this ontology](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_absurdp (conc) Checks if the concept is '_absurd'](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_add (conc a) Enriches the concept definition in the ontology with the other concept](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_all (h) Returns the list of all concepts](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_concept (h name) Returns the concept associated with this name](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_contain (large_conc conc) Check if large_conc contains conc](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_create (h name (conc)) Creates a new concept definition with a name. The concept description can also be provided](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_find (h conc) Checks if a concept list has a name in the ontology](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_intersect (conc a) Checks if two concepts have concepts in common](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_list (conc) Returns the list of concepts stored in concepts](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_ontology (conc) Returns the ontology in which this concept is declared](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[ontology_remove (conc a) Removes a concept from another concept definition in the ontology](https://github.com/naver/lispe/wiki/5.11-Ontologies)

[or : or Boolean](https://github.com/naver/lispe/wiki/5.2-Functions#or-or-boolean)

[ord (str) Returns the Unicode codes of each character of 'str'](https://github.com/naver/lispe/wiki/5.8-Strings)

[over: (over 'function lst)](https://github.com/naver/lispe/wiki/5.2-Functions#over-over-function-list)

[padding str c nb Pads the string str with c string up to nb characters](https://github.com/naver/lispe/wiki/5.8-Strings)

[piecewise_constant_distribution (nb inter) Piecewise constant distribution ](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[piecewise_linear_distribution (nb inter) Piecewise linear distribution ](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[pipe : (pipe)](https://github.com/naver/lispe/wiki/5.2-Functions#pipe-pipe)

[poisson_distribution (nb (alpha 1) Poisson distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[pop : (pop e cle)](https://github.com/naver/lispe/wiki/5.2-Functions#pop-pop-e-cle)

[popfirst : (popfirst e)](https://github.com/naver/lispe/wiki/5.2-Functions#popfirst-popfirst-e)

[poplast : (poplast e)](https://github.com/naver/lispe/wiki/5.2-Functions#poplast-poplast-e)

[prettify : (prettify l)](https://github.com/naver/lispe/wiki/5.2-Functions#prettify-prettify-l)

[prgx (exp (str)) Creates a posix regular expression from a string](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_find (exp str (pos 0)) Searches in 'str' for the sub-string that matches the posix regular expression from 'pos'.](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_find_i (exp str (pos 0)) Returns the positions in 'str' of the sub-string that matches the regular expression from 'pos'](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_findall (exp str (pos 0)) Searches in 'str' all the sub-strings that matches the posix regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_findall_i (exp str (pos 0)) Returns the positions in 'str' of all the sub-strings that matches the regular expression.](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_match (exp str) Checks that 'str' matches the posix regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_replace (exp str rep) Replaces 'str' by 'rep' via a posix regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[prgx_split (exp str) Split 'str' via a posix regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[print : (print e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#print-print-e1-e2--en)

[printerr : (printerr e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#printerr-printerr-e1-e2--en)

[printerrln : (printerrln e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#printerrln-printerrln-e1-e2--en)

[println : (println e1 e2 .. en)](https://github.com/naver/lispe/wiki/5.2-Functions#println-println-e1-e2--en)

[punctuationp (str) Checks if the string contains only punctuation](https://github.com/naver/lispe/wiki/5.8-Strings)

[push : (push l a)](https://github.com/naver/lispe/wiki/5.2-Functions#push-push-l-a)

[pushfirst : (pushfirst l a)](https://github.com/naver/lispe/wiki/5.2-Functions#pushfirst-pushfirst-l-a)

[pushlast : (pushlast l a)](https://github.com/naver/lispe/wiki/5.2-Functions#pushlast-pushlast-l-a)

[pushtrue : (pushtrue l a)](https://github.com/naver/lispe/wiki/5.2-Functions#pushtrue-pushtrue-l-a)

[quote : (quote arg)](https://github.com/naver/lispe/wiki/5.2-Functions#quote-quote-arg)

[radian (val) converts from degree into radian](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[random (nb) returns a random value between 0 and nb](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[random_choice (nb list initial) returns a list of nb random values among the elements in 'list', and (initial/size list) > 1](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[range : (range initial limit step)](https://github.com/naver/lispe/wiki/5.2-Functions#range-range-initial-limit-step)

[rangein : (rangein initial limit step)](https://github.com/naver/lispe/wiki/5.2-Functions#rangein-rangein-initial-limit-step)

[real: real part of a complex number](https://github.com/naver/lispe/wiki/5.2-Functions#real)

[realpath (path) Returns the full path corresponding to a partial path](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[replace (str fnd rep (index)) Replaces all sub-strings from index (default value is 0](https://github.com/naver/lispe/wiki/5.8-Strings)

[replaceall : (replaceall object search replace)](https://github.com/naver/lispe/wiki/5.2-Functions#replaceall-replaceall-object-search-replace)

[resetmark: resets marks for controlling infinite loops](https://github.com/naver/lispe/wiki/5.2-Functions#resetmark)

[return : (return a)](https://github.com/naver/lispe/wiki/5.2-Functions#return-return-a)

[reverse : (reverse l local)](https://github.com/naver/lispe/wiki/5.2-Functions#reverse-reverse-l-local)

[rfind : (find chaine subch)](https://github.com/naver/lispe/wiki/5.2-Functions#rfind-find-chaine-subch)

[rgx (exp (str)) Create a regular expression from a string](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_find (exp str (pos 0)) Searches in 'str' the sub-string that matches the regular expression from 'pos'](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_find_i (exp str (pos 0)) Returns the positions in 'str' of the sub-string that matches the regular expression from 'pos'](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_findall (exp str (pos 0)) Searches in 'str' all the sub-strings that matches the regular expression.](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_findall_i (exp str (pos 0)) Returns the positions in 'str' of all the sub-strings that matches the regular expression.](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_match (exp str) Checks that 'str' matches the regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_replace (exp str rep) Replaces 'str' by 'rep' via a regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[rgx_split (exp str) Split 'str' via a regular expression](https://github.com/naver/lispe/wiki/5.9-Regular-Expressions)

[right (str nb) Returns the last 'n' characters on the right](https://github.com/naver/lispe/wiki/5.8-Strings)

[rint (val) returns the closest integer using the current rounding method with exception if the result is different](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[rotate : (rotate x nb)](https://github.com/naver/lispe/wiki/5.2-Functions#rotate-rotate-x-booleannb)

[round (val) returns the nearest integer, following the rounding rules](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[scanlist : (scanlist action let)](https://github.com/naver/lispe/wiki/5.2-Functions#scanlist-scanlist-action-lst)

[second (date (d -1)) second(int d): returns the second (d = -1) or modifies it](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[segment (str (point) Splits the string into a list of tokens](https://github.com/naver/lispe/wiki/5.8-Strings)

[segment_e (str (point) same as 'segment' but keeps the blanks](https://github.com/naver/lispe/wiki/5.8-Strings)

[segmenter (keepblanks point), returns the segmenter which is used in instruction segment](https://github.com/naver/lispe/wiki/5.8-Strings)

[select: (select c1 c2 c3)](https://github.com/naver/lispe/wiki/5.2-Functions#select-select-c1-c2-c3)

[self : (self e1 e2..)](https://github.com/naver/lispe/wiki/5.2-Functions#self-self-e1-e2)

[set: _set, sets, seti, setn_](https://github.com/naver/lispe/wiki/5.2-Functions#set-set-sets-setn-seti)

[set@ : modify container at positions k1...kn](https://github.com/naver/lispe/wiki/5.2-Functions#set-set-container-k1-k2-k3kn-value)

[set@@ : same as _setrange_](https://github.com/naver/lispe/wiki/5.2-Functions#set-set-container-beg-end-value)

[set@@@ : same as _setshape_](https://github.com/naver/lispe/wiki/5.2-Functions#setshape-setshape-container-shape-k1-k2-k3kn-value)

[set_tokenizer_operators (rules a_set), modify the set of operators with which "%o" is associated](https://github.com/naver/lispe/wiki/5.8-Strings)

[set_tokenizer_rules (rules lst), change the rules in memory to a new ensemble. Rules are then recompiled on the fly](https://github.com/naver/lispe/wiki/5.8-Strings)

[setdate(y (m -1) (d -1) (H -1) (M -1) (S -1)) setdate(y,m,d,H,M,S): Creates a date from its compasantes (-1 for the default value)](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[setenv (name value) Creates or modifies an environment variable](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[setg : (setg label valeur)](https://github.com/naver/lispe/wiki/5.2-Functions#setg-setg-label-valeur)

[seth : (seth label value)](https://github.com/naver/lispe/wiki/5.2-Functions#seth-set-a-value-in-the-common-thread-space)

[setq : (setq label value)](https://github.com/naver/lispe/wiki/5.2-Functions#setq-setq-label-valeur)

[setrange : modify container between position b e](https://github.com/naver/lispe/wiki/5.2-Functions#setrange-setrange-container-beg-end-value)

[setshape : (setshape container shape k1...kn value)](https://github.com/naver/lispe/wiki/5.2-Functions#setshape-setshape-container-shape-k1-k2-k3kn-value)

[shift: (shift op lst (nb))](https://github.com/naver/lispe/wiki/5.2-Functions#shift-shift-op-lst-nb)

[short: (short e)](https://github.com/naver/lispe/wiki/5.2-Functions#short-short-e)

[shorts: (shorts e)](https://github.com/naver/lispe/wiki/5.2-Functions#shorts-shorts-e)

[shuffle (list) randomly mixes items in a list](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[sign : (sign e)](https://github.com/naver/lispe/wiki/5.2-Functions#sign-sign-e)

[signp : (signp e)](https://github.com/naver/lispe/wiki/5.2-Functions#signp-signp-e)

[sin (val) calculates the sinus](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[sinh (val) calculates the hyperbolic sinus](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[size : (size e)](https://github.com/naver/lispe/wiki/5.2-Functions#size-size-e)

[sleep: (sleep tm)](https://github.com/naver/lispe/wiki/5.2-Functions#sleep-sleep-tm)

[slice list size](https://github.com/naver/lispe/wiki/5.2-Functions#slice-slice-lst-size)

[socket_blocking (sock flag) if 'flag' is true the socket works in 'blocking' mode otherwise in 'non blocking' mode](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_close (sock (socketClientId -1)) Close a socket. On the server side if 'socketClientId' is provided (it is the value returned by wait()) it closes the client socket otherwise it closes the current socket.](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_connect (hostname port) connect to the server](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_create (port nblients (hostname)) create a server if hostname is omitted then the local hostname is used](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_get (sock (socketClientId -1)) get one character from a socket in a non Tamgu environment. On the server side 'socketClientId' is the value returned by 'wait()'. Use 'get()' on the client side](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_gethostname (sock) return the current host name](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_getpeername (sock socketClientId) return the current peer name](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_port (sock) return the current port number](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_read (sock (socketClientId -1)) read a string on a socket. On the server side 'socketClientId' is the value returned by 'wait()'. Use 'read()' on the client side](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_receive (sock nb (socketClientId -1)) read a string on a socket in a raw environment. On the server side 'socketClientId' is the value returned by 'wait()'. Use 'receive()' on the client side](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_send (sock str (socketClientId -1)) write the string s on the socket in a non Tamgu environment. On the server side num is the value returned by wait()'. Use 'send(string s)' on the client side](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_settimeout (sock tm) Set a time out of 't' seconds on the socket](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_wait (sock) wait for a client to connect and returns its socket id](https://github.com/naver/lispe/wiki/5.12-Sockets)

[socket_write (sock str (socketClientId -1)) write the string s on the socket. On the server side num is the value returned by wait()'. Use 'write(s)' on the client side](https://github.com/naver/lispe/wiki/5.12-Sockets)

[sort : (sort a list)](https://github.com/naver/lispe/wiki/5.2-Functions#sort-sort-comparator-list)

[space : (call functions defined in a space)](https://github.com/naver/lispe/wiki/5.2-Functions#space-space-name-)

[split (str fnd) Splits the string into sub-strings according to a given string](https://github.com/naver/lispe/wiki/5.8-Strings)

[splite (str fnd) Same as split but keeps the empty strings](https://github.com/naver/lispe/wiki/5.8-Strings)

[sqlite_begin (sqlitev mode) to enter commit mode: default mode is DEFERRED other modes are: IMMEDIATE and EXCLUSIVE](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_close (sqlitev) close a database](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_commit (sqlitev) the SQL command are then processed. It should finish a series of commands initiated with a begin](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_create (sqlitev table (() args)) create a table in a database with the arguments tablename,col1,col2:(create sql "table1" "name TEXT PRIMARY KEY")](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_execute (sqlitev command) execute a raw sql command.](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_insert (sqlitev table (() columns)) insert a line in a table: (insert sql "table1" "name" nm "age" i)](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_open (sqlitev dbname) open a database](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_process (sqlitev command) process a sql command with results handled in a 'loop'](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqlite_run (sqlitev command) execute a sql command](https://github.com/naver/lispe/wiki/5.14-SQLite-Library)

[sqrt (val) calculates the square root](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[startwith: (startwith str fnd)](https://github.com/naver/lispe/wiki/5.2-Functions#startwith)

[string : (string e)](https://github.com/naver/lispe/wiki/5.2-Functions#string-string-e)

[stringp : (stringp e)](https://github.com/naver/lispe/wiki/5.2-Functions#stringp-stringp-e)

[strings : (strings e)](https://github.com/naver/lispe/wiki/5.2-Functions#strings-strings-e)

[student_distribution (nb (alpha 1)) Student T-Distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[swap : (swap l p1 (p2))](https://github.com/naver/lispe/wiki/5.2-Functions#swap--swap-lst-p1-p2)

[switch](https://github.com/naver/lispe/wiki/5.2-Functions#switch-switch-v-c0-codes-c1-codes-true-final_action)

[takelist: (takelist condition list)](https://github.com/naver/lispe/wiki/5.2-Functions#takelist-takelist-condition-list)

[takenb: (takenb nb lst)](https://github.com/naver/lispe/wiki/5.2-Functions#takenb-takenb-nb-lst-beginning-true)

[tally: (tally m)](https://github.com/naver/lispe/wiki/5.2-Functions#tally)

[tan (val) calculates the tangent](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[tanh (val) calculates the hyperbolic tangent](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[tgamma (val) calculates the gamma function](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[threadclear : clear protected list for threads](https://github.com/naver/lispe/wiki/5.2-Functions#threadclear-threadclear-namespace)

[threadretrieve : protected list for threads](https://github.com/naver/lispe/wiki/5.2-Functions#threadretrieve-threadretrieve-namespace)

[threadspace : (threadspace...)](https://github.com/naver/lispe/wiki/5.2-Functions#threadspace)

[threadstore : (threadstore namespace e)](https://github.com/naver/lispe/wiki/5.2-Functions#threadstore-threadstore-namespace-e)

[to_list: (to_list object)](https://github.com/naver/lispe/wiki/5.2-Functions#to_list-to_list-object)

[to_llist: (to_llist object)](https://github.com/naver/lispe/wiki/5.2-Functions#to_llist-to_llist-object)

[to_tensor: (to_tensor object)](https://github.com/naver/lispe/wiki/5.2-Functions#to_tensor)

[tokenize (rules str (types)), tokenize a string using a specific tokenizer, can also returns the type of each element](https://github.com/naver/lispe/wiki/5.8-Strings)

[tokenizer (), returns a copy of the main tokenizer](https://github.com/naver/lispe/wiki/5.8-Strings)

[tokenizer_display (rules), display the rules as indented automata](https://github.com/naver/lispe/wiki/5.8-Strings)

[tokenizer_main (), returns the main tokenizer of LispE, which used to tokenize LispE code](https://github.com/naver/lispe/wiki/5.8-Strings)

[trace : (trace bool)](https://github.com/naver/lispe/wiki/5.2-Functions#trace-trace-bool)

[transducer ((filename)) create a transducer object](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_add (trans value (normalize true) (latintable 1)) add a dictionary to the automaton](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_build (trans inputfile outputfile (normalize true) (latintable 1)) Build a transducer file out of a text file containing on the first line surface form, then on next line lemma+features](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_compilergx (trans (regular nil) (vector nil) (name nil)) Compile a regular expression combined with a vector and store it with name. If no parameters compile the 'regular' expressions for numbers.](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_factorize (trans) factorize the arcs and states of the automaton.](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_flags () Display the edit distance flags](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_load (trans filename) Load a transducer](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_lookdown (trans word (lemma 0)) lookdow for the surface form matching a word+pos+features. lemma is optional: if set to 1 or 2 then the string to look for is only a lemma. If set to 2, it also returns the features with the surface form](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_lookup (trans word (threshold 0) (flags 0)) lookup for a word with a threshold and flags](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_parse (trans sentence (option 0) (threshold 0) (flags 0)) parse a sentence based on lexicon content](https://github.com/naver/lispe/wiki/5.15-Transducer)

[transducer_store (trans name (normalize true) (latintable 1)) store an automaton](https://github.com/naver/lispe/wiki/5.15-Transducer)

[tree: (tree k v k v kv)](https://github.com/naver/lispe/wiki/5.2-Functions#tree-dictionary-indexed-on-sorted-strings)

[treei: (treei k v k v kv)](https://github.com/naver/lispe/wiki/5.2-Functions#treei-dictionary-indexed-on-sorted-integers)

[treen: (treen k v k v kv)](https://github.com/naver/lispe/wiki/5.2-Functions#treen-dictionary-indexed-on-sorted-numbers)

[trigger: (trigger key)](https://github.com/naver/lispe/wiki/5.2-Functions#trigger-trigger-key)

[trim (str) Cuts all 'space' characters](https://github.com/naver/lispe/wiki/5.8-Strings)

[trim0 (str) remove '0' at the end of the string](https://github.com/naver/lispe/wiki/5.8-Strings)

[trimleft (str) Trim all 'space' characters to the left](https://github.com/naver/lispe/wiki/5.8-Strings)

[trimright (str) Cuts all 'space' characters to the right](https://github.com/naver/lispe/wiki/5.8-Strings)

[trunc (val) returns the nearest integer whose absolute value is lower](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[type : (type e)](https://github.com/naver/lispe/wiki/5.2-Functions#type-type-e)

[uniform_distribution (nb (alpha 0) (beta 1)) Uniform discrete distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[unique: (unique lst)](https://github.com/naver/lispe/wiki/5.2-Functions#unique-unique-lst)

[upper (str) is capitalized](https://github.com/naver/lispe/wiki/5.8-Strings)

[upperp (str) Checks if the string is only capitalized](https://github.com/naver/lispe/wiki/5.8-Strings)

[use : (use bib)](https://github.com/naver/lispe/wiki/5.2-Functions#use-use-bib)

[uuid : Universally Unique Identifier](https://github.com/naver/lispe/wiki/5.2-Functions#uuid-universally-unique-identifier)

[values@: (values@ dictionary)](https://github.com/naver/lispe/wiki/5.2-Functions#values-values-dict)

[vowelp (str) Checks if the string only contains vowels](https://github.com/naver/lispe/wiki/5.8-Strings)

[wait : wait for threads to end](https://github.com/naver/lispe/wiki/5.2-Functions#wait-wait-for-threads-to-end)

[waiton: (waiton key)](https://github.com/naver/lispe/wiki/5.2-Functions#waiton-waiton-key)

[weekday (date) weekday(): returns the day of the week](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[weibull_distribution (nb (alpha 1) (beta 1)) weibull distribution](https://github.com/naver/lispe/wiki/5.5-Math-and-Random-Functions)

[while : (while (condition) instruction1 instruction2 ...)](https://github.com/naver/lispe/wiki/5.2-Functions#while-while-condition-instruction1-instruction2-)

[whilein : (whilein var lst condition instruction1 instruction2 ...)](https://github.com/naver/lispe/wiki/5.2-Functions#whilein-whilein-var-lst-condition-instruction1-instruction2-)

[xml_child (node) Return the first child node](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_content (node) Return the node content](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_line (node) Return the node line number](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_load (pathname) Load an XML document](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_name (node) Return the node name](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_namespace (node) Return the node name space](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_next (node) Return the next node](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_nodeid (node) Return the node internal id](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_parent (node) Return the parent node](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_parse (buffer) Load an XML document](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_previous (node) Return the previous node](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_properties (node) Return the node properties](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_root (doc) Return the root node of the document](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_setnodeid (node id) Set an internal numerical value to the current xml node](https://github.com/naver/lispe/wiki/5.13-XML)

[xml_type (node) Return the node type](https://github.com/naver/lispe/wiki/5.13-XML)

[xor : Exclusive Boolean or](https://github.com/naver/lispe/wiki/5.2-Functions#xor-or-boolean-exclusive)

[year (date (d -1)) year(int d): returns the year (d = -1) or modifies it](https://github.com/naver/lispe/wiki/5.6-System-Functions)

[yearday (date) yearday(): returns the number of the day in the year](https://github.com/naver/lispe/wiki/5.6-System-Functions)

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
