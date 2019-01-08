Predicates can be composed with each other in more elaborate ways using the angled brackets `⟨…⟩`.

Predicate compositions are considered to be user defined predicates (like `{…}`) and are numeroted as such.

Compositions can contain other compositions.


## `⟨ab⟩` - Sandwiches

Sandwiches are a composition of 2 predicates `a` and `b`. It gets translated as such:

    ⟨ab⟩    ->   {[I,J]∧Ia.bJ∧}

Example usage (input `[]`): find a permutation of `I`

## `⟨abc⟩` - Forks

Forks are compositions of 3 predicates `a`, `b` and `c`. It gets translated as such:

    ⟨abc⟩   ->   {aI&cJ∧I;Jb}

Example usage: average of a list of integers

    <a href=https://tio.run/##SypKTM6ozMlPN/r//9H8Fdr6OY/mr/z/P9pQx0jHWMck9n8UAA>⟨+/l⟩</a>