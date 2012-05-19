## Unification

core.logic was designed with extensibility in mind. You may want to unify your own custom data structures - not only the ones provided for by Clojure. To see how this can be done we'll use Datomic Datum's as an example.

For the following examples, assume the following ns declaration:

```clojure
(ns example
  (:use [datomic.api :only [db q] :as d])
  (:require [clojure.core.logic :as l]))
```

In order for your custom data structure to participate in unification it must implement <code>IUnifyTerms</code>. But before that you should go ahead and define a protocol for unification with _your_ data structure. It should look something like this:

```clojure
(defprotocol IUnifyWithDatum
  (unify-with-datum [u v s]))
```

Now we can implement <code>IUnifyTerms</code> For Datomic Datums like so:

```clojure
(extend-type datomic.db.Datum
  l/IUnifyTerms
  (l/unify-terms [u v s]
    (unify-with-datum v u s)))
```

<code>u</code> is of course the Datum, <code>v</code> is other structure being unified with and <code>s</code> is the substitutions map. This code simply calls the new protocol function defined by your custom unification protocol.

There are now some base cases we must handle - unification with <code>nil</code> as well as the default unification behavior. Generally these should just return <code>false</code> (_Note in the near future failed unification will probably be required to return nil_).

```clojure
(extend-protocol IUnifyWithDatum
  nil
  (unify-with-datum [v u s] false))

(extend-type Object
  IUnifyWithDatum
  (unify-with-datum [v u s] false))
```

In the case of Datums we probably would like unification to possibly succeed with any sensible instance of <code>clojure.lang.Sequential</code>. This is because Datums are 4 element tuples. We now implement a simple function that does this. Again returning <code>false</code> for failed unification. 

```clojure
(defn unify-with-datum* [v u s]
  (loop [i 0 v v s s]
    (if (== i 4)
      (if (seq v)
        false
        s)
      (if-let [s (l/unify s (first v) (nth u i))]
        (recur (inc i) (next v) s)
        false))))
```

<code>v</code> will be an instance of <code>clojure.lang.Sequential</code>, <code>u</code> will be the Datum and <code>s</code> will be the current substitutions map. It should be clear here that Datums may only unify with instances of <code>clojure.lang.Sequential</code> containing only 4 elements. This code simply unifies each element in the current substition - creating a new substitution which _must_ be used for the next unification attempt. If all the elements of <code>v</code> and <code>u</code> unify, we return the new (possibly changed) substitutions map.

Unification is a binary operation - we must handle the possibility of a Datum appearing as the left or right operand.

```clojure
(extend-type clojure.lang.Sequential
  IUnifyWithDatum
  (unify-with-datum [v u s]
    (unify-with-datum* v u s)))

(extend-type datomic.db.Datum
  l/IUnifyWithSequential
  (l/unify-with-seq [v u s]
    (unify-with-datum* u v s)))
```

There is nothing more to do. Datums can now participate in unification.