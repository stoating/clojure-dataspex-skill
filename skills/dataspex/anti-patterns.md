# Dataspex Anti-Patterns

## Contents

- Forgetting to uninspect
- Inspecting with the same label unexpectedly
- Server port conflicts
- History growing unbounded
- Inspecting non-serializable values remotely
- Using `inspect` in production builds
- Wrong namespace for ClojureScript

---

## Forgetting to `uninspect`

`inspect` on a watchable ref installs a watcher. Forgetting `uninspect` leaks
watchers and keeps values alive after the ref is no longer in use.

```clojure
;; Always pair inspect with uninspect in teardown
(dataspex/inspect "Store" store)
;; ... later, in component teardown or REPL cleanup:
(dataspex/uninspect "Store")
```

For namespace-reload-safe dev loops, put `uninspect` in the reload hook.

---

## Reusing Labels Unintentionally

Every call to `inspect` with the same label *updates* the existing inspector
and appends a history entry. If you use the same label in two unrelated places,
they will overwrite each other's data:

```clojure
;; These clobber each other
(dataspex/inspect "Debug" user-map)
(dataspex/inspect "Debug" product-map)

;; Use unique labels
(dataspex/inspect "User"    user-map)
(dataspex/inspect "Product" product-map)
```

---

## Server Port Conflicts

If a Dataspex server is already running on port 7117 and you call
`inspect` with a different `:server-port`, the existing server is kept and a
warning is printed. Dataspex does not start a second server.

```clojure
;; Explicit control avoids surprises
(dataspex/stop-server!)
(dataspex/start-server! {:port 8888})
(dataspex/inspect "Data" my-data {:start-server? false})
```

---

## History Growing Unbounded

The default `:history-limit` is 25. For frequently-changing atoms (e.g. a
high-frequency event stream), this is fine. For sources that produce thousands
of changes, raise the limit deliberately or disable history:

```clojure
;; Disable history for high-churn data
(dataspex/inspect "Events" event-source {:track-changes? false})

;; Or raise the limit explicitly
(dataspex/inspect "Log" log-atom {:history-limit 200})
```

---

## Inspecting Non-Serializable Values Remotely

When using `connect-remote-inspector`, all data is serialized over HTTP using
Transit/EDN. Values that cannot be serialized (raw JVM objects, open streams,
functions, threads) will either error or be lost.

Summarize or datafy non-serializable values before inspecting:

```clojure
(require '[clojure.datafy :as d])
(dataspex/inspect "Thread" (d/datafy (Thread/currentThread)))
```

---

## Using `inspect` in Production Builds

Dataspex is a development tool. Keep it out of production ClojureScript builds
by placing `inspect` calls inside `:dev`-only namespaces or guarding them with
`goog.DEBUG`:

```clojure
;; In a dev-only namespace (excluded from release builds)
(ns my-app.dev
  (:require [dataspex.core :as dataspex]))

(defn init! []
  (dataspex/inspect "State" app-state))
```

In shadow-cljs, put `dataspex` under a `:dev` source path that is excluded from
the `:release` build. Don't add `dataspex.core/inspect` calls in namespaces
that ship to end users.

---

## Wrong Namespace for ClojureScript

There is a separate `dataspex.core` namespace for Clojure (JVM) and
ClojureScript. The Clojure version starts a Jetty server; the ClojureScript
version does not. Both share the same public API (`inspect`, `uninspect`,
`inspect-taps`, etc.) but they are different compilation targets.

In a `.cljc` file, use reader conditionals if you need to reference
platform-specific functions. In almost all cases, a dedicated dev namespace per
platform is cleaner:

```clojure
;; dev/my_app/dev.clj   — JVM dev entry point
;; dev/my_app/dev.cljs  — ClojureScript dev entry point
```

---

## Calling `inspect-taps` Multiple Times

`inspect-taps` creates a new `TapInspector` with its own tap handler each
time it is called. Calling it twice registers duplicate tap handlers:

```clojure
;; Only call once per session
(dataspex/inspect-taps)

;; To reset, uninspect first
(dataspex/uninspect-taps)
(dataspex/inspect-taps)
```
