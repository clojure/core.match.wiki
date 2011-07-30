## Literals

## Seqs
### Syntax

```clojure
(defn match-seq [x]
  (match [x]
         [[]]         1
         [[1]]        2 
         [[1 _]]      3
         [[1 & rest]] 4))
```

```clojure
(match-seq [])
;=> 1

(match-seq [1])
;=> 2 or 4

(match-seq [1 2])
;=> 3 or 4

(match-seq [1 2 3])
;=> 4
```

```clojure
(def matrix (build-matrix [x y z]                                                                                                                                                                                                                 
                          [[1 2] 3 4] 1))
(specialize matrix [1 2])
;; should produce a new matrix with a row that looks like
;; [1 2 nil 3 4] :occurrences [x0 x1 xr y z]                                                                                                                                                                                                          
```

This new matrix should have a constraint that enforces left right order until the
vector occurrences are cleared. Simple way, we could put metadata on the seq
occurence symbols ^:seq-occurrence, if the first occurrence has this metadata
we always specialize the first column.

Perhaps we should also add metadata on the occurrence so we know how to bind this
occurrence in the switch node. 

```clojure
^{:bind-expr '(if (nil? x)
                  (fail-node)
                  (let [x0 (first x)
                        x (rest x)]))}
```

## Maps

## Or Patterns

## Types

## Records

## Guards

## Java Classes

## Structural sharing & dealing with recur

## Integrating core.logic