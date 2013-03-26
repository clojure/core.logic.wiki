Now that we've lived with the constraint framework for eight months
there are some clearer paths towards improvement.

## Explicit constraint removal, and redundant var walking

We've just eliminated explicit constraint id management from
master. The last annoying bit of explicit management foisted on people
writing constraint solvers is explicit constraint removal if a
constraint is entailed. Related to this annoyance is the performance
issues around `relevant?`, `runnable?`, and constraint invocation.

A possible approach that addresses the current shortcomings:

```clj
(defn !=fdc [u v]
  (reify 
    IEnforceableConstraint
    IConstraintOp
    (-rator [_] `!=fd)
    (-rands [_] [u v])
    IConstraintStep
    (-step [this s]
      (let-dom s [u du v dv]
        (let [su? (singleton-dom? du)
              sv? (singleton-dom? dv)])
          (reify
            IRunnable
            (-runnable? [_ s]
              (and (domain? du) (domain? dv) (or su? suv?)))
            IEntailed
            (-entailed? [_ s]
              (disjoint? du dv))
            IEnforce
            (-enforce [_ s]
              (cond
                (and su? sv? (= du dv)) nil
                su? (when-let [vdiff (difference dv du)]
                    ((process-dom v vdiff) s))
                :else (when-let [udiff (difference du dv)]
                        ((process-dom u udiff) s)))))))
    IConstraintWatchedStores
    (-watched-stores [this] #{::subst ::fd})))
```

`IConstraintStep` allows us get the latest domains provide that
information to any subsequent steps, regardless of the order in which
we might run them - this is important as the order varies between when
the constraint runs the first time and when it runs from the
constraint store.

This also means the current implementations are mostly a mechanical
transformation to this style.

We should look more closely how much constraint definitions will have
to change. To reiterate the big benefits:

* No more explicit removal of constraints
* Better approach to avoiding multiple var / domain lookups
* Better pre/post entailment checking story

An open question - what will happen when a constraint gets queued,
runs, and yet changes nothing? We should probably add the vars even if
they don't trigger other constraints.

### Other Constraints

The above outlined approach would benefit FD constraints the most,
consider what `!=` would like look:

```clj
(defn new-prefix [p a]
  (loop [sp (seq p) p p]
    (if sp
      (let [[x v] (first sp)
            xv (walk* a x)
            vv (walk* a v)]
        (cond
          (= xv vv) (recur (next sp) (dissoc p x))
          (nil? (unify a xv vv)) nil
          :else (recur (next sp) (assoc (dissoc p x) xv vv))))
      p)))

(defn !=c [p]
  (reify
    ITreeConstraint
    IReifiableConstraint
    (-reifyc [this v r a]
      (let [p* (-reify a (map (fn [[lhs rhs]] `(~lhs ~rhs)) p) r)]
        (if (empty? p*)
          '()
          `(~'!= ~@p*))))
    IConstraintOp
    (-rator [_] `!=)
    (-rands [_] (seq (recover-vars p)))
    IConstraintStep
    (-step [this s]
      (reify
        IRunnable
        (-runnable? [_ s]
           (when (some #(not= (walk s %) %) (recover-vars p))))
        IEntailed
        (-entailed? [this _ _]
          (empty? p))
        IEnforce
        (-enforce [_ s]
          (let [p (new-prefix p s)]
            (if p
              (when-not (empty? p)
                ((updatecg (with-meta (!=c p) (meta this)) a))
              a))))))
    IConstraintWatchedStores
    (-watched-stores [this] #{::subst})))
```

## Disjunctive Constraints

Disequality is a disjunctive constraint. Currently our disequality
implementation involves some ugliness and inefficiency because we
cannot express disjunctive constraints in the current framework - only
conjuctive constraints. We would like to express that some constraint
is satisfied if even one of its subconstraints is satisfied. At the
same time we would still like to reify disequality constraints in a
straightforward manner.

## Subsumed Constraints

If we gave each constraint an identifier we could know if a constraint
is already in the constraint store.

```
(+fd x y z) ;; identifier [+fd x y z]
```

`+fd` here is a symbol and `x`, `y`, `z` are root vars. The constraint
store could have a new field which simply stores this representation
in a Clojure set.

Perhaps this system is good enough for disequality constraint
subsumption since we'll be storing the subconstraints? If so we could
avoid normalizing disequality constraints in the constraint store.
