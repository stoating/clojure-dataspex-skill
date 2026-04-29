# Dataspex: Inspecting Data

## Contents

- Plain values
- Atoms and watchable refs
- Taps
- Datascript connections
- Datomic connections
- Datalevin and Datahike connections
- JavaScript objects (ClojureScript)
- Hiccup data

---

## Plain Values

Any EDN-compatible value can be inspected:

```clojure
(dataspex/inspect "User" {:id 42 :name "Ada" :roles #{:admin :user}})
(dataspex/inspect "Items" [{:id 1 :title "A"} {:id 2 :title "B"}])
(dataspex/inspect "Token" "eyJhbGciOiJSUzI1NiJ9...")  ; JWT auto-decoded
```

Calling `inspect` again with the same label replaces the view and appends to
the audit trail.

---

## Atoms and Watchable Refs

Pass any `IDeref` + `IWatchable` value and Dataspex watches it automatically:

```clojure
(def state (atom {:page :home}))
(dataspex/inspect "State" state)

;; Every swap! or reset! updates the UI live and records a diff in the audit trail
(swap! state assoc :page :settings)
```

History is bounded by `:history-limit` (default 25). Set `:track-changes? false`
to disable diff recording:

```clojure
(dataspex/inspect "Cache" cache-atom {:track-changes? false})
```

---

## Taps

`inspect-taps` creates a special inspector that collects `tap>` values:

```clojure
;; Clojure
(dataspex/inspect-taps)           ;; default label "Taps"
(dataspex/inspect-taps "My taps") ;; custom label

;; ClojureScript
(dataspex.core/inspect-taps)

;; Values submitted with tap> now appear in Dataspex
(tap> {:event :user-login :user-id 99})

;; Remove the tap inspector
(dataspex/uninspect-taps)
(dataspex/uninspect-taps "My taps")
```

The tap inspector stores up to 100 tapped values by default. Each entry shows
the timestamp as its key.

---

## Datascript Connections

Require `dataspex.core` alongside `datascript.core`; Dataspex auto-extends
Datascript types when `dataspex.datascript` is loaded (which `dataspex.core`
does via side-effect):

```clojure
(require '[datascript.core :as d])
(require '[dataspex.core :as dataspex])

(def schema
  {:person/name   {}
   :person/friends {:db/valueType   :db.type/ref
                    :db/cardinality :db.cardinality/many}})

(def conn (d/create-conn schema))

(dataspex/inspect "People DB" conn)

;; Transactions update the inspector live
(d/transact! conn [{:person/name "Ada"} {:person/name "Grace"}])
```

Dataspex shows the Datascript database with browseable indexes and entities.
Ref attributes render as navigable links.

---

## Datomic Connections

Datomic support loads automatically when `com.datomic/peer` is on the classpath:

```clojure
(require '[datomic.api :as d])
(require '[dataspex.core :as dataspex])

(def conn (d/connect "datomic:mem://mydb"))

(dataspex/inspect "Datomic" conn)
```

Dataspex renders Datomic databases similarly to Datascript, including entities,
indexes, and reverse refs.

---

## Datalevin and Datahike Connections

Datalevin and Datahike are supported when their respective libraries are on the
classpath. Load `dataspex.core` and pass the connection directly:

```clojure
;; Datalevin
(require '[datalevin.core :as dl])
(def conn (dl/create-conn "/tmp/mydb" schema))
(dataspex/inspect "Datalevin" conn)

;; Datahike
(require '[datahike.api :as dh])
(def conn (dh/connect {:store {:backend :mem :id "test"}}))
(dataspex/inspect "Datahike" conn)
```

---

## JavaScript Objects (ClojureScript)

Dataspex automatically renders JavaScript objects, arrays, `js/Date`, `js/Event`,
DOM element properties (`NodeList`, `NamedNodeMap`, etc.), and JWT strings
without any configuration:

```clojure
(dataspex/inspect "Event" js/window.event)
(dataspex/inspect "DOM"   js/document.body)
(dataspex/inspect "JS obj" #js {:foo 1 :bar [2 3]})
```

---

## Hiccup Data

Vectors that look like hiccup are detected and can be rendered in "source" view
(syntax-highlighted EDN) or displayed as a collapsible hiccup tree. Pass
`:default-hiccup-folding-level` to control initial depth:

```clojure
(dataspex/inspect "View" [:div {:class "card"}
                           [:h1 "Title"]
                           [:p "Body"]]
                  {:default-hiccup-folding-level 2})
```
