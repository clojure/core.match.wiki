Fail Nodes
---

Potentially lots of useful information can be given with a fail node.

Comprehensive Pattern Rows
---

Simple pattern comprehensiveness warnings can be given, for example

```clojure
(match [x]
       [1] 1)
```

This pattern matrix can fall through.

Might give warning:

```
Warning: Non-comprehensive pattern matrix
```

Reporting on matching-so-far
---

```clojure
(match [x]
       [1] 1)
```
