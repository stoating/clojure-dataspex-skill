# Dataspex Setup and API

## Contents

- Dependencies
- Basic usage (Clojure)
- Basic usage (ClojureScript)
- `inspect` options
- Server management (JVM only)
- `uninspect`

---

## Dependencies

tools.deps:

```clojure
{:aliases
 {:dev
  {:extra-deps {no.cjohansen/dataspex {:mvn/version "2026.04.1"}}}}}
```

Leiningen:

```clojure
{:profiles {:dev {:dependencies [[no.cjohansen/dataspex "2026.04.1"]]}}}
```

shadow-cljs (`:extra-deps` or `package.json` is not needed; add via deps.edn alias or `:dependencies` in `shadow-cljs.edn`):

```clojure
;; deps.edn
{:aliases {:dev {:extra-deps {no.cjohansen/dataspex {:mvn/version "2026.04.1"}}}}}
```

---

## Basic Usage (Clojure / JVM)

```clojure
(require '[dataspex.core :as dataspex])

;; Inspect a plain value — updates Dataspex each time called with the same label
(dataspex/inspect "Config" {:db-url "jdbc:postgresql://localhost/mydb"
                            :env     :dev})

;; Inspect an atom — automatically watched; changes appear live with audit trail
(def store (atom {:user nil :cart []}))
(dataspex/inspect "App state" store)

;; Stop inspecting
(dataspex/uninspect "App state")
```

Calling `inspect` on the JVM automatically starts the HTTP server on port 7117
(unless `:start-server?` is false). Open the browser extension and connect to
`http://localhost:7117`.

---

## Basic Usage (ClojureScript)

```clojure
(ns my-app.dev
  (:require [dataspex.core :as dataspex]))

;; Inspect an atom
(defonce app-state (atom {:page :home :user nil}))
(dataspex/inspect "App state" app-state)

;; Inspect a plain value
(dataspex/inspect "Route" {:handler :home :params {}})

;; Stop inspecting
(dataspex/uninspect "App state")
```

The ClojureScript build runs in-process; the browser extension reads data
through the devtools panel. No server is started automatically.

---

## `inspect` Options

Both Clojure and ClojureScript accept an optional map as the third argument:

| Option | Platform | Default | Description |
|--------|----------|---------|-------------|
| `:track-changes?` | both | `true` | Record a history/audit trail of changes |
| `:history-limit` | both | `25` | Maximum number of history entries kept |
| `:max-height` | both | `nil` | Pixel height cap for the inspector panel |
| `:ns-aliases` | both | `nil` | Map of namespace symbol → alias symbol for display |
| `:default-hiccup-folding-level` | both | `nil` | Initial fold depth for hiccup trees |
| `:start-server?` | JVM only | `true` | Auto-start HTTP server on first `inspect` call |
| `:server-port` | JVM only | `7117` | Port for the HTTP server |

```clojure
;; ClojureScript — keep last 50 revisions
(dataspex/inspect "Events" event-log {:history-limit 50})

;; JVM — use a specific port, no auto-start
(dataspex/inspect "DB" conn {:start-server? false})
(dataspex/start-server! {:port 8888})
```

---

## Server Management (JVM Only)

```clojure
(dataspex/start-server!)              ;; starts on default port 7117
(dataspex/start-server! {:port 8888}) ;; starts on a custom port
(dataspex/stop-server!)               ;; shuts down the running server
(dataspex/get-server-info)            ;; returns {:port ...} or nil
```

`start-server!` is idempotent — calling it again stops the old server first.
`inspect` calls `start-server!` automatically unless `:start-server?` is false.

---

## `uninspect`

```clojure
(dataspex/uninspect "App state")  ;; removes from UI, stops watching atom/ref
(dataspex/uninspect "Config")     ;; safe to call even if label was never inspected
```

Always call `uninspect` when tearing down a component or ending a dev session
to prevent stale watchers.
