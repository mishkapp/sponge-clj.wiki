Scripts are actually sets of expressions that will be loaded in one namespace(`sponge-clj.script.sandbox`). Since all scripts are loaded in one namespace they are all running in "global scope", that means that symbol(variable) or function defined in one script will be available in all scripts (technically only in those scripts that will be loaded *after* script where symbol is defined, but there still is [declare](https://clojuredocs.org/clojure.core/declare)). Also, all scripts loaded in namespace that already has some useful imports, so, you don't need to write imports in the beginning of each script, at least for sponge-clj functions (also you can use [clojure.string](https://clojuredocs.org/clojure.string) functions with `str/` prefix e.g. [str/lower-case](https://clojuredocs.org/clojure.string/lower-case)), but you still able to use hand made imports (probably you need [namespace dir](https://github.com/mishkapp/sponge-clj/wiki/Namespace_Directory))

## Load order

All script will be loaded in order sorted by its path, let's look through an example

```
scripts/
  dir1/
    script1.clj
  dir2/
    script2.clj
  script3.clj
  awesome.clj
```

Here scripts will be loaded in this order: 
* `awesome.clj`
* `dir1/script1.clj`
* `dir2/script2.clj`
* `script3.clj`

To make sorting easier, you can use number prefixes for each script, for example: 
* `10_script.clj` 
* `20_script.clj`
* `30_items.clj`

Why 10 and 20 but not 1 and 2? Now, if you want to add script that needs to be executed *after* `10_script.clj` but *before* `20_script.clj`, you can just create `15_script.clj` and you're done!

Remember that sorting done in this way: `symbols (?,.-_ etc.) -> numbers (0-9) -> letters (a-zA-Z)`

Only `*.clj` files will be loaded as scripts