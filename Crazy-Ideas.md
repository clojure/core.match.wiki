h1. Order

Could Logos help us determine equivalent terms elegantly?
Perhaps that's what Rich Hickey meant about implication? We don't want to pay for a runtime logic engine though. For example, the following in Standard ML would be problematic.

```clojure
(defm precip
  ([n] :guard [(integer? n)] (/ 1 n))
  ([0] 0))
```

We could use the guard to test the literal to reorder the statements.

h1. Redundancy

Will add something here

h1. Using rules to optimize predicates

```clojure
(?- complement even? odd?)
(?- complement odd? even?)

(defm record-match [a b]
  ([(A. 0) 1])
  ([(A. x) 3] [(even? x)])
  ([(A. 1) b])
  ([(A. x) b] [(odd? x)]))
```

There's no way normally to know that two predicates are complementary. By allowing users to define logical rules we can alway emit the most optimized decision tree.

It's important that rules for a particular argument are non-overlapping. 
