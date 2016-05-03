#Standard Built-Ins

Below are the standard built-in predicates of Brachylog. All of them have one Input and one Output, denoted respectively by `?` and `.` in each of the predicate's description.

|Symbol|Name|                                        Description|
|:----:|:--------------:|:----------------------------------------------------------------------------------------
| `a`    | | 
| `b`    | Behead | <ul><li>On lists: unifies `.` with `?` minus its first element</li><li>On strings: unifies `.` with `?` minus the first character</li><li>On numbers: unifies `.` with `?` minus its first digit</li></ul>
| `c`    | Concatenate | 
| `d`    | Duplicates | 
| `e`    | Enumerate | 
| `f`    | Findall | 
| `g`    |  | 
| `h`    | Head | <ul><li>On lists: unifies `.` with the first element of `?`</li><li>On strings: unifies `.` with the first character of `?`</li><li>On numbers: unifies `.` with the first element of `?`</li></ul>
| `i`    |  | 
| `j`    |  | 
| `k`    |  | 
| `l`    | Length | Unifies `.` with the length of `?` (number of elements / number of characters / number of digits). Can be used to unify `?` with a list of length `.`
| `m`    | Member | 
| `n`    |  | 
| `o`    | Order | Unifies `.` with `?` sorted in ascendent order, according to the standard order of terms in Prolog
| `p`    | Permute | Unifies `.` with a permutation of `?` (elements / characters / digits). Backtracking on this predicate will produce each possible permutation exactly once
| `q`    |  | 
| `r`    | Reverse | Unifies `.` with the reverse of `?`
| `s`    | Subset | Unifies `.` with a subset of `?` (elements / characters / digits). Only the subsets that have the same ordering as `?` are valid. Backtracking on this predicate will produce each one of those subsets exactly once
| `t`    |  | 
| `u`    |  | 
| `v`    |  | 
| `w`    | Write | 
| `x`    | Xterminate | 
| `y`    |  |
| `z`    |  | 
| `&`    | Call Predicate | 
| `+`    | Plus | 
| `-`    | Minus | 
| `*`    | Multiply | 
| `/`    | Divide | 
| `^`    | Power | 
| `%`    | Modulus | 
| `=`    | Equal | 
| `<`    | Less | 
| `>`    | Greater | 
| `<=`   | Less-equal | 
| `>=`   | Greater-equal | 


