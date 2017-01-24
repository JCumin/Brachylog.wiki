

|Symbol|Name|Subscript|                               Description|
|:----:|:--------------:|:------:|:----------------------------------------------------------------------------------------|
| `≤` | Less-equal | Default = 0 <br> 1 | `? ≤ .` <br> `?` is a non-decreasing list
| `≥` | Greater-equal | Default = 0 <br> 1 | `? ≥ .` <br> `?` is a non-increasing list
| `∈` | Contains | Default <br> `I` | `.` contains `?` <br> `.` contains `?` at index `I`
| `∋` | In | Default <br> `I` | `.` is an element of `?` <br> `.` is the `I`th element of `?`
| `⊆` | Superset | Default = 0 | `?` is an ordered subset of `.`
| `⊇` | Subset | Default = 0 | `.` is an ordered subset of `?`
| `↔` | Reverse | Default = 0 | `.` is the reverse of `?`
| `↕` |  | Default |  
| `↑` |  | Default |  
| `↓` |  | Default |  
| `↰` | Call predicate | Default <br> `I` | Call the current predicate recursively <br> Call the `I`th predicate
| `↺` | Circular permute<br>counterclockwise | Default = 1 <br> `I` | Circular permute ccw once <br> Circular permute ccw `I` times  
| `↻` | Circular permute<br>clockwise | Default = 1 <br> `I` | Circular permute cw once <br> Circular permute cw `I` times
| `√` | Root | Default = 2 <br> `I` | Square root <br> `I`th root
| `⌉` | Ceil | Default = 0 <br> 1 | `.` is the max of `?` <br> `. = ceil(?)`
| `⌋` | Floor | Default = 0 <br> 1 | `.` is the min of `?` <br> `. = floor(?)`
| `⟦` | Range ascending | Default = 0 <br> 1 <br> 2 | `. = [0, …, ?]` <br> `. = [1, …, ?]` <br> `. = [?⌋, ?⌉]`
| `⟧` | Range descending | Default = 0 <br> 1 <br> 2 | `. = [?, …, 0]` <br> `. = [?, …, 1]` <br> `. = [?⌉, ?⌋]``  
| `ℕ` | Natural integer | Default = 0 <br> | `? = . ≥ 0` <br> `? = . ≥ I`
| `ℤ` | Integer | Default <br> `I` | `? = .` is any integer <br> `? = . ≤ -I`
| `ℝ` | Float | Default <br> `I` | `? = .` is a float <br> Convert `?` from int to float `.`
| `∅` | Empty | Default | `? = [] ∨ "" ∨ 0 ∨ 0.0`. `.` ignored
| `≠` | Different | Default | All elements of `? = .` are different
| `≡` |  | Default | 
| `÷` | Integer division | Default = 0 <br> `I` | `? = [A,B]`, `. = floor(A/B)` <br> `. = floor(?/I)` 
| `×` | Multiply | Default = 0 <br> `I` | `.` is the product of element of `?` <br> `. = ? × I`
| `%` | Modulo | Default = 0 <br> `I` | `? = [A,B]`, `. = A mod B` <br> `. = ? mod I`
| `&` |  | Default | 
| `*` | Exp | Default = 0 <br> 1 <br> 2 <br> 3 <br> 4 <br> 5 <br> 6 <br> 7 <br> 8 <br> 9 <br> 10 <br> 11 <br> 12 <br> 13| `. = exp(?)` <br> `. = ln(?)` <br> `. = cos(?)` <br> `. = sin(?)` <br> `. = tan(?)` <br> `. = arccos(?)` <br> `. = arcsin(?)` <br> `. = arctan(?)` <br> `. = cosh(?)` <br> `. = sinh(?)` <br> `. = tanh(?)` <br> `. = arcosh(?)` <br> `. = arsinh(?)` <br> `. = artanh(?)`
| `+` | Plus | Default <br> 1 <br> 2 |  
| `-` | Minus | Default <br> 1 <br> 2 |  
| `/` | Divide | Default <br> 1 <br> 2 |  
| `<` | Less | Default <br> 1 <br> 2 |  
| `=` | Equal | Default <br> 1 <br> 2 |  
| `>` | Greater | Default <br> 1 <br> 2 |  
| `\` | Transpose | Default <br> 1 <br> 2 |  
| `^` | Power | Default <br> 1 <br> 2 |  
| `a` |  | Default <br> 1 <br> 2 |  
| `b` | Behead | Default <br> 1 <br> 2 | 
| `c` | Concatenate | Default <br> 1 <br> 2 | 
| `d` | Duplicates | Default <br> 1 <br> 2 | 
| `e` |  | Default <br> 1 <br> 2 | 
| `f` |  | Default <br> 1 <br> 2 | 
| `g` | Group | Default <br> 1 <br> 2 | 
| `h` | Head | Default <br> 1 <br> 2 | 
| `i` |  | Default <br> 1 <br> 2 | 
| `j` | Juxtapose | Default <br> 1 <br> 2 | 
| `k` | Knife | Default <br> 1 <br> 2 | 
| `l` | Length | Default <br> 1 <br> 2 | 
| `m` |  | Default <br> 1 <br> 2 | 
| `n` |  | Default <br> 1 <br> 2 | 
| `o` | Order | Default <br> 1 <br> 2 | 
| `p` | Permute | Default <br> 1 <br> 2 | 
| `q` |  | Default <br> 1 <br> 2 | 
| `r` |  | Default <br> 1 <br> 2 | 
| `s` | Substring | Default <br> 1 <br> 2 | 
| `t` | Tail | Default <br> 1 <br> 2 | 
| `u` |  | Default <br> 1 <br> 2 | 
| `v` |  | Default <br> 1 <br> 2 | 
| `w` | Write | Default <br> 1 <br> 2 | 
| `x` | Xterminate | Default <br> 1 <br> 2 | 
| `y` |  | Default <br> 1 <br> 2 | 
| `z` | Zip | Default <br> 1 <br> 2 | 
| `ạ` | To codes | Default <br> 1 <br> 2 | 
| `ḅ` | Blocks | Default <br> 1 <br> 2 | 
| `ḍ` | Dichotomize | Default <br> 1 <br> 2 | 
| `ẹ` | Elements | Default <br> 1 <br> 2 | 
| `ḥ` |  | Default <br> 1 <br> 2 | 
| `ị` | To number | Default <br> 1 <br> 2 | 
| `ḳ` |  | Default <br> 1 <br> 2 | 
| `ḷ` | Lowercase | Default <br> 1 <br> 2 | 
| `ṃ` |  | Default <br> 1 <br> 2 | 
| `ṇ` | Split lines | Default <br> 1 <br> 2 | 
| `ọ` |  | Default <br> 1 <br> 2 | 
| `ṛ` | Random element | Default <br> 1 <br> 2 | 
| `ṣ` | Shuffle | Default <br> 1 <br> 2 | 
| `ṭ` |  | Default <br> 1 <br> 2 | 
| `ụ` | Uppercase | Default <br> 1 <br> 2 | 
| `ṿ` |  | Default <br> 1 <br> 2 | 
| `ẉ` | Writeln | Default <br> 1 <br> 2 | 
| `ỵ` |  | Default <br> 1 <br> 2 | 
| `ẓ` |  | Default <br> 1 <br> 2 | 
| `ȧ` | Absolute value | Default <br> 1 <br> 2 | 
| `ḃ` | Base | Default <br> 1 <br> 2 | 
| `ċ` | Coerce | Default <br> 1 <br> 2 | 
| `ḋ` | Prime decomposition | Default <br> 1 <br> 2 | 
| `ė` |  | Default <br> 1 <br> 2 | 
| `ḟ` | Factorial | Default <br> 1 <br> 2 | 
| `ġ` |  | Default <br> 1 <br> 2 | 
| `ḣ` |  | Default <br> 1 <br> 2 | 
| `ṁ` |  | Default <br> 1 <br> 2 | 
| `ṅ` | Negate | Default <br> 1 <br> 2 | 
| `ȯ` |  | Default <br> 1 <br> 2 | 
| `ṗ` | Prime | Default <br> 1 <br> 2 | 
| `ṙ` | Random number | Default <br> 1 <br> 2 | 
| `ṡ` | To string | Default <br> 1 <br> 2 | 
| `ṫ` |  | Default <br> 1 <br> 2 | 
| `ẇ` |  | Default <br> 1 <br> 2 | 
| `ẋ` |  | Default <br> 1 <br> 2 | 
| `ẏ` |  | Default <br> 1 <br> 2 | 
| `ż` |  | Default <br> 1 <br> 2 |
| `≜` | Label | Default <br> 1 <br> 2 | 