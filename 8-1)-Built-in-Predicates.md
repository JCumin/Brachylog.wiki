All built-in predicates act like user-defined predicates as described in the previous section: they have one Input variable `?` and one Output variable `.`. However, built-in predicates also have a *subscript*, which is an additional parameter which can change the behavior of the predicate.

For example, the built-in predicate `+`, by default, applies the constraint that the sum of the elements of `?` must result in `.`. In that case, the input is necessarily a list. However, the built-in predicate `+₁`, with subscript `₁`, applies the constraint that `? + 1 = .` (i.e. incrementation).

It is possible to indicate that a value of `?` must be used as a subscript for the predicate, using `₍` and `₎` (*first* and *last*). For example, in `["test",2]∋₎`, `2` (the last  element of the Input) will be used as subscript for `∋`.

A lack of subscript means that the predicate uses its default behavior (which may be the same as the behavior for a specific subscript, see the list below).

## List of built-in predicates

|Symbol|Name|Subscript|                      Description|
|:----:|:--------------:|:------:|:----------------------------------------------------------------------------------------|
| `≤` | Less-equal | Default=0 <br> 1 | `? ≤ .` <br> `?` is a non-decreasing list
| `≥` | Greater-equal | Default=0 <br> 1 | `? ≥ .` <br> `?` is a non-increasing list
| `∈` | Contains | Default <br> `I` | `.` contains `?` <br> `.` contains `?` at index `I`
| `∋` | In | Default <br> `I` | `.` is an element of `?` <br> `.` is the `I`th element of `?`
| `⊆` | Superset | Default=0 | `?` is an ordered subset of `.`
| `⊇` | Subset | Default=0 | `.` is an ordered subset of `?`
| `↔` | Reverse | Default=0 | `.` is the reverse of `?`
| `↕` |  | Default |  
| `↑` |  | Default |  
| `↓` |  | Default |  
| `↰` | Call predicate | Default <br> `I` | Call the current predicate recursively <br> Call the `I`th predicate
| `↺` | Cyclically <br> permute<br>counterclockwise | Default=1 <br> `I` | Cyclically permute ccw once <br> Cyclically permute ccw `I` times  
| `↻` | Cyclically <br> permute<br>clockwise | Default=1 <br> `I` | Cyclically permute cw once <br> Cyclically permute cw `I` times
| `√` | Root | Default=2 <br> `I` | Square root <br> `I`th root
| `⌉` | Ceil | Default=0 <br> 1 | `.` is the max of `?` <br> `. = ceil(?)`
| `⌋` | Floor | Default=0 <br> 1 | `.` is the min of `?` <br> `. = floor(?)`
| `⟦` | Range ascending | Default=0 <br> 1 <br> 2 <br> 3 <br> 4 <br> 5 <br> 6 | `. = [0, …, ?]` <br> `. = [1, …, ?]` <br> `. = [?⌋, …, ?⌉]` <br> `. = [?⌋, …, ?⌉ - 1]` <br> `. = [?⌋ + 1, …, ?⌉]` <br> `. = [0, …, ? - 1]` <br> `. = [1, …, ? - 1]`
| `⟧` | Range descending | Default=0 <br> 1 <br> 2 <br> 3 <br> 4 <br> 5 <br> 6 | `. = [?, …, 0]` <br> `. = [?, …, 1]` <br> `. = [?⌉, …, ?⌋]` <br> `. = [?⌉ - 1, …, ?⌋]` <br> `. = [?⌉, …, ?⌋ + 1]` `. = [? - 1, …, 0]` <br> `. = [? - 1, …, 1]`
| `ℕ` | Natural integer | Default=0 <br> `I` | `? = . ≥ 0` <br> `? = . ≥ I`
| `ℤ` | Integer | Default <br> `I` | `? = .` is any integer <br> `? = . ≤ -I`
| `ℝ` | Float | Default <br> `I` | `? = .` is a float <br> Convert `?` from int to float `.`
| `∅` | Empty | Default | `? = [] ∨ "" ∨ 0 ∨ 0.0`. `.` ignored
| `≠` | Different | Default | All elements of `? = .` are different
| `≡` |  | Default | 
| `÷` | Integer division | Default=0 <br> `I` | `? = [A,B]`, `. = floor(A/B)` <br> `. = floor(?/I)` 
| `×` | Multiply | Default=0 <br> `I` | `.` is the product of element of `?` <br> `. = ? × I`
| `%` | Modulo | Default=0 <br> `I` | `? = [A,B]`, `. = A mod B` <br> `. = ? mod I`
| `*` | Exp | Default=0 <br> 1 <br> 2 <br> 3 <br> 4 <br> 5 <br> 6 <br> 7 <br> 8 <br> 9 <br> 10 <br> 11 <br> 12 <br> 13| `. = exp(?)` <br> `. = ln(?)` <br> `. = cos(?)` <br> `. = sin(?)` <br> `. = tan(?)` <br> `. = arccos(?)` <br> `. = arcsin(?)` <br> `. = arctan(?)` <br> `. = cosh(?)` <br> `. = sinh(?)` <br> `. = tanh(?)` <br> `. = arcosh(?)` <br> `. = arsinh(?)` <br> `. = artanh(?)`
| `+` | Plus | Default=0 <br> `I` | `.` is the sum of elements of `?` <br> `. = ? + I`
| `-` | Minus | Default=0 <br> `I` | `.` is the difference of elements of `?` <br> `. = ? - I`
| `/` | Divide | Default=0 <br> 1 <br> `I` | `? = [A,B]`, `. = A/B` <br> `. = 1/?` <br> `. = ?/I`
| `<` | Less | Default=0 <br> 1 | `? < .` <br> `?` is an increasing list
| `=` | Equal |Default=0 | All elements of `?` are equal
| `>` | Greater | Default=0 <br> 1 | `? > .` <br> `?` is a decreasing list
| `\` | Transpose | Default=0 | `. = ?ᵀ`
| `^` | Power | Default=0 <br> `I` | `? = [A,B]`, `. = A^B` <br> `. = ?^I`
| `a` | Adfix | Default  <br> 0 <br> 1| `.` is an adfix of `?` <br> `.` is a prefix of `?` <br> `.` is a suffix of `?` 
| `b` | Behead | Default=1 <br> `I` | `. = ?` minus the head <br> `. = ?` minus the first `I` elements
| `c` | Concatenate | Default=0 <br> `I` | Concatenate `?` into `.` <br> Concatenate `?` into `.`, `length(?) = I`
| `d` | Duplicates | Default=0 | `.` is `?` without duplicates
| `e` |  | Default | 
| `f` | Factors | Default | `.` is the list of factors of `?`
| `g` | Group | Default=1 <br> `I` | `. = [?]` <br> `. = […[?]…]` (nested `I` times)
| `h` | Head | Default=1 | `.` is the first element of `?`
| `i` | Index | Default <br> 1 | `. = [E,I]`, `E` is the `I`th element of `?` <br> Same as default but 1-indexed
| `j` | Juxtapose | Default=2 <br> `I` | `.` is `?` concatenated with `?` <br> `.` is `?` concatenated `I` times
| `k` | Knife | Default=1 <br> `I` | `. = ?` minus the tail <br> `. = ?` minus the last `I` elements
| `l` | Length | Default <br> `I` | `.` is the length of `?` <br> `. = ?` has length `I`
| `m` |  | Default | 
| `n` |  | Default | 
| `o` | Order | Default=0 <br> 1 | `.` is `?` sorted in ascending order <br> `.` is `?` sorted in descending order
| `p` | Permute | Default=0 | `.` is a permutation of `?`
| `q` |  | Default | 
| `r` |  | Default | 
| `s` | Substring | Default <br> `I` | `.` is a substring of `?` <br> `.` is a substring of `?` of length `I`
| `t` | Tail | Default=1 | `.` is the last element of `?`
| `u` |  | Default | 
| `v` |  | Default | 
| `w` | Write | Default=0 <br> 1 | Write `?` to `STDOUT`. `.` ignored <br> `? = [A,B]`, write `A` with [format](http://www.swi-prolog.org/pldoc/man?predicate=format/2) `B`
| `x` | Xterminate | Default=0 | `? = [H\|T]`, `.` is `H` with elements of `T` removed
| `y` |  | Default | 
| `z` | Zip | Default <br><br> 0 <br><br> 1 <br><br> | `.` is elements of `?` zipped together, cycles on elements shorter than the longest one <br> `.` is elements of `?` zipped together, stops once the shortest element is depleted <br> `.` is elements of `?` zipped together, does not cycle on short elements
| `ạ` | To codes | Default | `.` is the list of char codes of string `?`
| `ḅ` | Blocks | Default | `.` concatenated is `?`. All elements  of elements of `.` are equal 
| `ḍ` | Dichotomize | Default=2 <br> `I` | `.` is `?` splitted in half <br> `.` is `?` splitted in `I` equal parts
| `ẹ` | Elements | Default | `.` is the list of elements of `?`. Automatically vectorizes
| `ḥ` |  | Default | 
| `ị` | To number | Default | `.` is the number represented by the string `?`
| `ḳ` |  | Default | 
| `ḷ` | Lowercase | Default | `.` is `?` lowercased
| `ṃ` |  | Default | 
| `ṇ` | Split lines | Default <br> 1 <br> 2 <br> 3 | `.` is the list of lines in the string `?` <br> `.` is `?` splitted on spaces <br> `.` is `?` splitted on spaces and lines <br> `? ṇṇ₁ᵐ .`
| `ọ` | Occurences | Default | `.` is a list of couples `[E∈?, number of E in ?]`
| `ṛ` | Random element | Default | `.` is a random element of `?`
| `ṣ` | Shuffle | Default | `.` is a random permutation of `?`
| `ṭ` |  | Default | 
| `ụ` | Uppercase | Default | `.` is `?` uppercased
| `ṿ` |  | Default | 
| `ẉ` | Writeln | `I` | Like `w` followed by a linebreak
| `ỵ` |  | Default | 
| `ẓ` |  | Default | 
| `ȧ` | Absolute value | Default | `. = abs(?)`
| `ḃ` | Base | Default=2 <br> `I` | `.` is the list of digits of `?` in base 2 <br> `.` is the list of digits of `?` in base `I`
| `ċ` | Coerce | Default <br> 1 <br> 2 | `.= ?` is a list <br> `. = ?` is an integer <br> `. = ?` is a string
| `ḋ` | Prime decomposition | Default | `.` is the list of prime factors of `?`
| `ė` |  | Default | 
| `ḟ` | Factorial | Default | `.` is the factorial of `?` 
| `ġ` | Groups | Default <br><br> `I`<br><br> | `.` is `?` splitted into groups of equal length (except maybe the last one) <br> `.` is `?` splitted into groups of length `I` (except maybe the last one)
| `ḣ` |  | Default | 
| `ṁ` | Matrix | Default <br> `I` | `. = ?` is a square matrix <br> `. = ?` is a `I×I` matrix
| `ṅ` | Negate | Default | `. = -I`
| `ȯ` |  | Default | 
| `ṗ` | Prime | Default | `. = ?` is a prime number
| `ṙ` | Random number | Default <br> 1 <br> 2 | `.` is a random number in `[0, ?]` <br> `.` is a random number in [0, 1] <br> `.` is a random number in `[A,B] = ?`
| `ṡ` | Sign | Default | `.` is the sign of `?`
| `ṫ` | To string | Default | `.` is the number `?` cast as a string
| `ẇ` |  | Default | 
| `ẋ` |  | Default | 
| `ẏ` |  | Default | 
| `ż` |  | Default |
| `≜` | Label | Default=0 <br><br> 1 | Affects an integer to `. = ?` (or their elements) that matches their constraints <br> Same as Default but in a random order.