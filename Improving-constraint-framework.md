We've just eliminated explicit constraint id management from master. The last annoying bit of explicit management foisted on people writing constraint solvers is explicit constraint removal if a constraint is entailed. Related to this annoyance is the performance issues around `relevant?`, `runnable?`, and constraint invocation.

A possible approach that addresses the current shortcomings:

```clj
(defn !=fdc [u v]
  (reify 
    IEnforceableConstraint
    IConstraintOp
    (-rator [_] `!=fd)
    (-rands [_] [u v])
    IEntailed
    (-entailed? [this vs]
      (disjoint? (get vs u) (get vs v)))
    IConstraintStep
    (-step [this s]
      (let-dom s [u du v dv]
        (let [du? (domain? du)
              su? (singleton-dom? du)
              dv? (domain? dv)
              sv? (singleton-dom? dv)]
          (and du? dv? (or su? sv?)
            (reify
              IRelevant
              (-relevant? [_ s]
                (not (-entailed? this {:u du :v dv})))
              IEnforce
              (-enforce [_ s]
                (cond
                  (and su? sv? (= du dv)) nil
                  
                  (disjoint? du dv) ((remcg this) s)
                  
                  su?
                  (when-let [vdiff (difference dv du)]
                    ((process-dom v vdiff) s))
                  
                  :else
                  (when-let [udiff (difference du dv)]
                    ((process-dom u udiff) s)))))))))
    IConstraintWatchedStores
    (-watched-stores [this] #{::subst ::fd})))
```

Note that `IConstraintStep` allows us to both do the pre-run `-relevant?` check and the `-enforce` step (`invoke` in master) without having to do multiple lookups for var values or domains. In master, the same lookups occur up to three times for a runnable & relevant constraint in master when invoked via `run-constraint`.

Also note that we have a new protocol `IEntailed` which takes a map that contains vars that have changed during domain processing. `-relevant?` just delegates to that. This means that prior to running a constraint we'll create a map that stores changes to vars - this is similar to how to how we track changes during unification. It looks like we can use `IConstraintWatchedStores` to know what changes to track!

We should look more closely how much constraint definitions will have to change. To reiterate the big benefits:

* No more explicit removal of constraints
* Better approach to avoiding multiple var / domain lookups
* Better pre/post entailment checking story
