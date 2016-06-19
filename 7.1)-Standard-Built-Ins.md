#Standard Built-Ins

Below are the standard built-in predicates of Brachylog. All of them have one Input and one Output, denoted respectively by `?` and `.` in each of the predicate's description.

|Symbol|Name|                                        Description|
|:----:|:--------------:|:----------------------------------------------------------------------------------------
| `a`    | Apply | Applies the last element of `?` (i.e. a predicate name) to each element of `?` but the last. If `?` contains only one element beside the predicate name, and it is a list, it will apply on each element of this list. `.` will be unified with the list of the outputs of the application of the predicate to each element.
| `b`    | Behead | <ul><li>On lists: unifies `.` with `?` minus its first element</li><li>On strings: unifies `.` with `?` minus the first character</li><li>On numbers: unifies `.` with `?` minus its first digit</li></ul>
| `c`    | Concatenate | Unifies `.` with the concatenation of all elements of `?`. All elements must be of the same type. Works on lists of strings/integers/lists.
| `d`    | Duplicates | Unifies `.` with `?` where only the first occurence of each element is kept. Works on lists, strings, numbers.
| `e`    | Enumerate | <ul><li>`?` is a string: unifies `.` with a character of `?`. Backtracking on this predicate will produce each character of `?` from left to right</li><li>`?` is an integer: unifies `.` with a digit of `?`. Backtracking on this predicate will produce each digit of `?` from left to right</li><li>`?` is a list: unifies `.` with an element of `?`. Backtracking on this predicate will produce each element of `?` from left to right</li><li>`? = [I,J], I <= J`: unifies `.` with an integer between `I` and `J` (inclusive). Backtracking on this predicate will produce each integer between `I` and `J` from smallest to biggest</li><li>`? = [I,J], I > J`: unifies `.` with an integer between `I` and `J` (inclusive). Backtracking on this predicate will produce each integer between `I` and `J` from biggest to smallest</li></ul>
| `f`    | Findall | Unifies `.` with a list of all possible variable bindings which satisfy a predicate P with this binding as output. `?` is used as input for P, except for the last argument, which is either an integer corresponding to the number of P, or an inline predicate declaration directly.
| `g`    | Group | Unify `.` with `[?]`
| `h`    | Head | <ul><li>On lists: unifies `.` with the first element of `?`</li><li>On strings: unifies `.` with the first character of `?`</li><li>On numbers: unifies `.` with the first digit of `?`</li></ul>
| `i`    | Iterate | `? = [Arg1,...,ArgN,I,Pred]`. Calls `Pred` with `[Arg1,...,ArgN]` as input. Then, calls `Pred` with the output of the previous call as input, etc. This is done `I` times, after which `.` is unified with the output of the last call of `Pred`.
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
| `t`    | Tail | <ul><li>On lists: unifies `.` with the last element of `?`</li><li>On strings: unifies `.` with the last character of `?`</li><li>On numbers: unifies `.` with the last digit of `?`</li></ul>
| `u`    |  | 
| `v`    | Void | True if `?` is either `[]`, `""`, `0` or `0.0`. `.` is an anonymous variable which will unify with anything.
| `w`    | Write | 
| `x`    | Xterminate | 
| `y`    |  |
| `z`    | Zip | 
| `&`    | Call Predicate | Calls the `I`th predicate with `[Arg1,...,ArgN]` as input, assuming that `? = [Arg1,...,ArgN,I]`. If the last element of `?` is not an integer, then the current predicate is recursively called. `.` Is unified with the output of that predicate call.
| `+`    | Plus | <ul><li>On one number: unifies `.` with the absolute value of `?` (or adds a constraint if it's an integer)</li><li>On integers: applies the constraint `. = A + B + ...`, where `? = [A:B:...]`</li><li>When one float is involved: does normal summing without constraints. Labelizes integers if needed</li></ul>
| `-`    | Minus | <ul><li>On one number: unifies `.` with the negation of `?` (or adds a constraint if it's an integer)</li><li>On integers: applies the constraint `. = A - B`, where `? = [A:B]`</li><li>When one float is involved: does normal subtraction without constraints. Labelizes integers if needed</li></ul>
| `*`    | Multiply | <ul><li>On integers: applies the constraint `. = A * B * ...`, where `? = [A:B:...]`</li><li>When one float is involved: does normal multiplication without constraints. Labelizes integers if needed</li></ul>
| `/`    | Divide | <ul><li>On one number: unifies `.` with the inverse of `?`</li><li>On integers: applies the constraint `. = A // B`, where `? = [A:B]`</li><li>When one float is involved: does normal division without constraints. Labelizes integers if needed</li></ul>
| `^`    | Power | <ul><li>On one number: unifies `.` with the exponential of `?`</li><li>On integers: applies the constraint `. = A ^ B`, where `? = [A:B]`</li><li>When one float is involved: does normal powering without constraints. Labelizes integers if needed</li></ul>
| `%`    | Modulus | Unifies `.` with `A mod B` where `? = [A:B]`. Only works on integers.
| `=`    | Equal | Labelizes `?` or the elements of `?` if it's a list. Unifies `.` with `?`.
| `<`    | Less | True if `? < .`. For integers, it adds a constraint. When one is an integer an the other is a float, this will labelize the integer.
| `>`    | Greater | True if `? > .`. For integers, it adds a constraint. When one is an integer an the other is a float, this will labelize the integer.
| `<=`   | Less-equal | True if `? <= .`. For integers, it adds a constraint. When one is an integer an the other is a float, this will labelize the integer.
| `>=`   | Greater-equal | True if `? >= .`. For integers, it adds a constraint. When one is an integer an the other is a float, this will labelize the integer.


