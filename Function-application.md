When writing compilers pattern matching is incredibly useful. Dan &
Will both recommend supporting function application.

```clj
(defn ->ast [expr]
  (match [expr]
    [['if (test :app ->ast) (then :app ->ast) (else :app ->ast)]]
    {:op :if :test test :then then :else else}))
```
