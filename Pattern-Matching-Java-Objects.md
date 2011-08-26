Match makes it simple to pattern match any Java object.

Simply extend a type to match.core/IMatchLookup and implement `val-at*`.

```clojure
(extend-type java.util.Date
  IMatchLookup
  (val-at* [this k not-found]
    (case k
      :year    (.getYear this)
      :month   (.getMonth this)
      :date    (.getDate this)
      :hours   (.getHours this)
      :minutes (.getMinutes this)
      not-found)))
```

We can now pattern match the Java Object as if it was any other map.

```clojure
match.perf=> (match [(java.util.Date. 2010 10 1 12 30)]
                    [{:year 2009 :month a}] a
                    [{:year (2010 | 2011) :month b}] b
                    :else :wrong)
10
```

# Matching Java Beans

`clojure.core/bean` makes pattern matching Java Beans incredibly easy.

```clojure
(extend-type java.awt.Color
  IMatchLookup
  (val-at* [this k not-found]
    (if-let [[_ v] (find (bean this) k)]
      v
      not-found)))
```

```clojure
match.core=> (match [java.awt.Color/black]
                    [{:red red :green green :blue blue}] [red green blue]
                    :else :error)
[0 0 0]
match.core=> (match [java.awt.Color/blue]
                    [{:red red :green green :blue blue}] [red green blue]
                    :else :error)
[0 0 255]
```