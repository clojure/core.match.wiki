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

## Maps

## Or Patterns

## Types

## Records

## Guards

## Java Classes

## Structural sharing & dealing with recur

## Integrating core.logic