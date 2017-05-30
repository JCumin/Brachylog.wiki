Metapredicates are built-in predicates that are applied on predicates. They are represented by superscript letters and directly follow the predicate on which you want to apply them.

Just like built-in predicates, metapredicates also have an additional parameter called the *superscript* that directly follows the metapredicate name. It can either be a series of superscript digits or one of `⁽` and `⁾` to indicate that the first/last element of the input must be used as superscript (like built-in predicates and subscripts).

For example, the code `pᶠ⁴²` can be read as *"find the first 42 permutations of the input"*.

## List of built-in metapredicates

|Symbol|Name|Superscript|                      Description|
|:----:|:--------------:|:------:|:----------------------------------------------------------------------------------------|
| `ᵃ` | Accumulate | Default = 1 <br> `I` | Same as `ⁱ` but the Input at each step is the list of accumulated results.
| `ᵇ` |  | Default | 
| `ᶜ` | Count | Default = 0 <br> 1 | Count all outputs of the predicate for `?` <br> Count all unique outputs of the predicate for `?`
| `ᵈ` | Declare | Default <br><br> 0 <br><br> 1 <br><br> 2 <br><br> | `? = [A,B], . = B`, call the pred. with `A` as input and `B` as output <br> `? = . = [A,B]`, call the pred. with `A` as input and `B` as output <br> `? = [A,B], . = A`, call the pred. with `B` as input and `A` as output <br> `? = . = [A,B]`, call the pred. with `B` as input and `A` as output
| `ᵉ` |  | Default | 
| `ᶠ` | Find | Default <br> `I` | Find all outputs of the predicate for `?` <br> Find the first `I` outputs of the predicate for `?`
| `ᵍ` | Group by | Default | Groups elements of `?` together into `.` if they generate the same output to the predicate.
| `ʰ` |  | Default | 
| `ⁱ` | Iterate | Default = 1 <br> `I` | Apply once the predicate to `?` <br> Apply `I` times the predicate to `?`
| `ʲ` |  | Default | 
| `ᵏ` |  | Default | 
| `ˡ` | Left fold | Default | `.` is the left fold of the predicate on `?`
| `ᵐ` | Map | Default = 1 <br> `I` | Map the predicate to each element of `?` <br> Nested map `I` times on `?`
| `ⁿ` |  | Default | 
| `ᵒ` | Order by | Default = 0 <br> 1 <br> 2 <br> 3 | `.` is `?` ordered  asc. by mapping the predicate <br> `.` is `?` ordered desc. by mapping the predicate <br> Same as 0 but `.` contains the elements of the map <br> Same as 1 but `.` contains the elements of the map
| `ᵖ` |  | Default | 
| `ʳ` | Right fold | Default | *Not implemented*
| `ˢ` | Select | Default | Find outputs of the predicate for each element of `?`
| `ᵗ` |  | Default | 
| `ᵘ` | Unique | Default <br> `I` | Find all unique outputs of the pred. for `?` <br> Find the first `I` unique outputs of the pred. for `?`
| `ᵛ` |  | Default | 
| `ʷ` |  | Default | 
| `ˣ` |  | Default | 
| `ʸ` |  | Default | 
| `ᶻ` | Zip | Default <br> 0 <br> 1 <br> 2 | Zip the input with the result of `ᵐ` on the pred. <br> Zip the input with the result of `ᶠ` on the pred. <br> Zip the result of `ᵐ` on the pred. with the input <br> Zip the result of `ᶠ` on the pred. with the input