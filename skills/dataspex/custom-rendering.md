# Dataspex: Custom Rendering

## Contents

- Protocol overview
- IRenderInline
- IRenderDictionary
- IRenderTable
- IRenderSource
- IRenderHiccup
- IPrefersView
- IDiffable / IAuditable
- ICopy
- INavigatable
- Extending via metadata

---

## Protocol Overview

All rendering protocols live in `dataspex.protocols`. Implement them on your
own types to control how Dataspex displays them. All protocols support
`:extend-via-metadata true`, so you can attach rendering logic at runtime
without defining a new type.

```clojure
(require '[dataspex.protocols :as dp])
```

The UI element keywords Dataspex uses internally live in `dataspex.ui`. The
most common ones:

| Keyword | Use |
|---------|-----|
| `::ui/code` | Inline monospace text |
| `::ui/token` | Syntax-colored token |
| `::ui/pill` | Small badge |

Import them with `[dataspex.ui :as-alias ui]`.

---

## IRenderInline

Controls how a value appears in a single line — inside a collection, as a map
key, in the audit trail summary, etc.

```clojure
(require '[dataspex.ui :as-alias ui])
(require '[dataspex.protocols :as dp])

(defrecord UserId [id]
  dp/IRenderInline
  (render-inline [_ _opts]
    [::ui/code (str "#user/id " id)]))
```

Return a hiccup vector. `opts` carries `:dataspex/path`, `:dataspex/inspectee`,
and the other display options. Keep inline renders short — they appear in dense
contexts.

---

## IRenderDictionary

Controls the expanded key-value view. Return a sequence of `{:label … :k … :v …}`
maps so Dataspex can render entries as navigable pairs, or return raw hiccup.

```clojure
(defrecord Point [x y]
  dp/IRenderInline
  (render-inline [_ _] [::ui/code (str "(" x ", " y ")")])

  dp/IRenderDictionary
  (render-dictionary [self opts]
    (hiccup/render-entries-dictionary self opts
      [{:label :x :k :x :v x}
       {:label :y :k :y :v y}])))
```

Use `dataspex.hiccup/render-entries-dictionary` to get consistent pagination,
navigation, and copy behaviour.

---

## IRenderTable

Controls whether and how a value renders as a table.

```clojure
(defrecord UserList [users]
  dp/IRenderTable
  (tableable? [_ _opts] true)
  (render-table [_ opts]
    (hiccup/render-table users opts)))
```

`tableable?` must return `true` for the table view to be offered in the UI.
Sequences of uniform maps are automatically table-able without implementing
this protocol.

---

## IRenderSource

Controls the "source" (syntax-highlighted EDN) view. Return a hiccup tree of
`::ui/code` elements, or delegate to the default renderer:

```clojure
(defrecord MyQuery [q]
  dp/IRenderSource
  (render-source [_ _opts]
    [::ui/code (pr-str q)]))
```

---

## IRenderHiccup

For types that are inherently hiccup-shaped and should render as markup:

```clojure
(defrecord HiccupComponent [tag attrs children]
  dp/IRenderHiccup
  (render-hiccup [self opts]
    (into [tag attrs] children)))
```

---

## IPrefersView

Declare which view should be selected by default when Dataspex opens your type:

```clojure
(require '[dataspex.views :as views])

(defrecord TableData [rows]
  dp/IPrefersView
  (get-preferred-view [_] ::views/table))
```

Available view keywords: `::views/inline`, `::views/dictionary`,
`::views/table`, `::views/source`.

---

## IDiffable and IAuditable

`IDiffable` tells Dataspex how to convert your type to a diffable form
(Dataspex uses Editscript under the hood):

```clojure
(defrecord VersionedMap [version data]
  dp/IDiffable
  (->diffable [_] data))
```

`IAuditable` lets your type supply its own audit summary and details for the
history panel:

```clojure
(defrecord Transaction [id ops]
  dp/IAuditable
  (get-audit-summary [_] (str (count ops) " operations"))
  (get-audit-details [_] ops))
```

---

## ICopy

Controls the text that ends up on the clipboard when the user clicks "copy":

```clojure
(defrecord UserId [id]
  dp/ICopy
  (copy-as-string [_] (str id)))
```

---

## INavigatable

Controls how Dataspex navigates into your type when the user drills down a path:

```clojure
(defrecord SparseMatrix [data]
  dp/INavigatable
  (nav-in [_ [row col & rest-path]]
    (data/nav-in (get-in data [row col]) rest-path)))
```

---

## Extending Via Metadata

All rendering protocols support `:extend-via-metadata true`. Use `with-meta`
to attach rendering behaviour without defining a record:

```clojure
(with-meta {:x 1 :y 2}
  {`dp/render-inline (fn [_ _] [::ui/code "Point(1,2)"])
   `dp/get-preferred-view (constantly ::views/dictionary)})
```

This is useful for one-off display customisation in dev tooling without
touching production types.
