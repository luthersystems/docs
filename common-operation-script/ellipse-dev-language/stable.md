---
description: What (stable f) promises, how utils:memoize-wrap uses it to cache ledger reads safely, and how to fix the errors it raises.
---

# Stable Functions and Caching

`(stable f)` marks a function as one that changes nothing. Substrate can then call it once and reuse the answer. The main use is a cache: `utils:memoize-wrap` of a stable function keeps each answer until the transaction writes. A slow lookup, such as a permission check, then runs once per argument between writes, not once per call.

Use `stable` only after every peer of the channel runs substrate v2.266.1 or later. An older peer does not have it.

The examples that use only ELPS run in your browser. The browser has no ledger and no `utils` package, so the cache examples show code only.

---

## What stable promises

A stable function promises that a call changes nothing that outlives the call. It may:

- compute new values (`+`, `assoc`, `map`, `sorted-map`);
- read state, the ledger included (`statedb:get`, `cc:storage-get`);
- log and trace (`debug-print`, `cc:infof`);
- raise an error with `error` or `assert`.

It may not:

- change a value in place, even one it made itself (`assoc!`, `dissoc!`, `append!`, `set!`, `stable-sort`);
- change global or host state (`set`, `defun`, a ledger write, a connector call);
- make a new name or ID (`gensym`, a random ID), because the answer would differ on each call;
- raise a business exception (`utils:set-exception`, `set-exception-business` and the like), because each one draws a random exception ID;
- call a helper that can raise one: `statedb:get-required`, and most `validations:validate-*` functions.

For a lookup that can fail, return `()` or raise a plain `error` in the stable function. Raise the business exception in the caller. Use `statedb:get` in place of `statedb:get-required`.

A forbidden call raises `impure-call` and does not run. This check applies in three cases:

- a cache made with `utils:memoize-wrap` or `utils:memoize` calls the function;
- a builtin calls the function as a callback, as `map` and `stable-sort` do;
- a merged toset page calls the function as its `ok?` filter.

Called directly, as `(f x)`, a stable function is not checked. It behaves like any other function.

```lisp
(set 'visible? (stable (lambda (doc) (not (get doc "deleted")))))
(set 'docs (list (sorted-map "id" 1)
                 (sorted-map "id" 2 "deleted" true)))

(list (stable? visible?)
      (select 'list visible? docs))
```

---

## Check a callback

Mark a callback `stable` to find one that changes state by mistake. A comparator that counts its calls, for example, makes a result that depends on how many comparisons the sort made. With the mark, the sort raises `impure-call` at the first change:

```lisp
(set 'calls 0)
(set 'counting< (lambda (a b) (set! calls (+ calls 1)) (< a b)))

(handler-bind ([impure-call (lambda (c &rest args) (list 'refused calls))])
  (stable-sort (stable counting<) (list 3 1 2)))
```

These builtins check a stable callback: `map`, `foldl`, `foldr`, `select`, `reject`, `all?`, `any?`, `stable-sort`, `insert-sorted` and `search-sorted`. A record checks a stable `:check` function too. They still call it for each element and save no answers. A callback without the mark is not checked.

---

## Stable is not pure

A pure function gives the same answer for the same arguments, always. A stable function does not promise that. It may read the ledger, so its answer changes when the data it read changes.

This is why the cache, not your function, decides when an answer is out of date. Substrate knows when the transaction writes, and it starts the cache again after each write. It does not know when these change:

- a Lisp global;
- a value the function captured, such as a local map from the `let` around it;
- a `utils:virtual-store`.

So a stable function must not read one that changes during the transaction. It must also not return `cc:storage-metrics` or `cc:tx-op-metrics`, because a read changes those counts and does not clear the cache. For example, with a global:

```lisp
;; Risky: a cached answer keeps the old rate after (set! rate 3)
(set 'rate 2)
(defun price (x) (* x rate))
(set 'price-cached (utils:memoize-wrap (stable price)))

;; Safe: the rate is an argument, so it is part of the cache key
(defun price (x rate) (* x rate))
(set 'price-cached (utils:memoize-wrap (stable price)))
```

A global that you set once at load time and never change is fine.

---

## Caching a ledger read

`utils:memoize-wrap` returns a function that caches answers by argument. What it caches depends on the mark:

| You write | The cache |
|---|---|
| `(utils:memoize-wrap f)` | Keeps every answer for the rest of the transaction, writes or not |
| `(utils:memoize-wrap (stable f))` | Keeps answers until the transaction writes, then starts again |

The first is right only for a function whose answer cannot change during the transaction. For a function that reads the ledger, it is a trap: after the transaction writes what the function read, a cached call returns the old value.

```lisp
(defun user-roles (user-id)
  (statedb:get (format-string "roles:{}" user-id)))

;; Wrong after a write to roles:...: the old roles stay cached
(set 'roles (utils:memoize-wrap user-roles))

;; Right: the cache clears when the transaction writes
(set 'roles (utils:memoize-wrap (stable user-roles)))
```

The `utils:memoize` macro, which replaces a global function with a cached copy, works the same way. Mark the function stable first:

```lisp
(set 'user-roles (stable user-roles))
(utils:memoize user-roles)
```

Some calls are never cached, with or without the mark. If an argument contains a decimal, a date, a timestamp or a function, the call runs your function each time, with no warning. The cache has no key for such a value. Errors are not cached either. Pass a string instead, such as `(decimal:decimal-string rate)`, and convert it inside the function.

The cache of a stable function also starts again in each new transaction. In a `defflow`, you can keep it in a local across an `await`, and it starts empty after the await. Do not do that with the cache of an unmarked function: it keeps answers from before the await. The lint check `flow-stale-memo` warns about both. For a stable function, you can silence it with `; nolint:flow-stale-memo`.

---

## When to mark a function stable

Mark a function stable when all of these are true:

- It is called often with the same arguments, so reusing answers saves work.
- It only reads and computes. It builds new values rather than changing the ones it was given.
- It reads no global, captured value or virtual store that changes during the transaction.

Permission checks, lookups and filters usually fit. A function that writes, records an audit entry or counts its calls does not.

---

## Fixing impure-call

`impure-call` names the call that broke the promise. `ignore-errors`, `try` and a catch-all handler do not catch it, so the mistake stays visible. Only a `handler-bind` that names `impure-call` does. The usual cause is a function that changes a value in place. Replace each changing call with the form that returns a new value:

| Change in place | Use instead |
|---|---|
| `(assoc! m k v)` | `(assoc m k v)` |
| `(dissoc! m k)` | `(dissoc m k)` |
| `(append! vec x)` | `(append 'vector vec x)` |
| `(set! x v)` | a new `let` binding |
| `(stable-sort less lst)` | sort before you call the stable function, and pass the sorted list in |

```lisp
(defun add-flag! (doc) (assoc! doc "flag" true) doc)   ; changes its argument
(defun add-flag (doc) (assoc doc "flag" true))         ; returns a new map
(set 'docs (list (sorted-map "id" 1)))

(list (handler-bind ([impure-call (lambda (c &rest args) (first args))])
        (map 'list (stable add-flag!) docs))
      (map 'list (stable add-flag) docs))
```

The rule is strict: a stable function may not change even a value it made itself. Write it with the copying forms throughout.

If the call is a ledger write, a connector call or another builtin that changes state, the function is not a candidate for stable. Remove the mark, or move the write out of the function.

---

## Do not change a cached answer

A cached function returns the same value to every call with the same arguments. If you change that value in place, every later call gets the changed value:

```lisp
(set 'roles (utils:memoize-wrap (stable user-roles)))

;; Wrong: changes the cached map for every later caller
(let ([r (roles "u1")])
  (assoc! r "admin" true))

;; Right: assoc returns a new map; the cached one is unchanged
(let ([r (assoc (roles "u1") "admin" true)])
  r)
```

`assoc` makes a new map, but the lists and maps inside it are still the cached ones. Changing one of those in place also changes the cached answer, and the lint check does not find it. Copy the whole answer first when you must change something inside it: `(copy (roles "u1"))`. See [Copying and Mutation](copying.md).

---

## Lint checks

`shirotester lint` finds these mistakes before the code runs:

| Check | Severity | Finds |
|---|---|---|
| `stable-mutation` | error | A call in a stable function that changes a value or global state, such as `assoc!` or `set` |
| `stable-unclassified-call` | error | A call in a stable function to a substrate builtin a stable call refuses, such as `statedb:put` |
| `stable-mutable-global` | warning | A stable function that reads a global the file changes |
| `memo-unmarked-read` | warning | `utils:memoize-wrap` or `utils:memoize` of an unmarked function that reads the ledger |
| `memo-result-mutated` | warning | A change in place to a value a cached function returned |

Each check reads the marked function itself, written inline or as a `defun` in the same file. Calls further down are checked when they run.
