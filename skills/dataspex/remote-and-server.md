# Dataspex: Remote Connections and the Server

## Contents

- JVM HTTP server
- Browser extension
- Remote inspector (ClojureScript → JVM server)
- Inspect from another process / mobile / Safari
- `inspect-remote` (show data from another host in your UI)

---

## JVM HTTP Server

When you call `dataspex/inspect` on the JVM, a Jetty HTTP server starts
automatically on port 7117 (unless `:start-server? false`):

```clojure
(require '[dataspex.core :as dataspex])

;; Auto-starts on 7117
(dataspex/inspect "Config" config)

;; Or control it explicitly
(dataspex/stop-server!)
(dataspex/start-server! {:port 8888})
(dataspex/get-server-info) ;; => {:port 8888}
```

The server implements Server-Sent Events (SSE) so the browser extension
receives live render updates without polling.

---

## Browser Extension

Install the extension:

- Chrome: [Chrome Web Store — Dataspex](https://chromewebstore.google.com/detail/dataspex/blgomkhaagnapapellmdfelmohbalneo)
- Firefox: [Firefox Add-ons — Dataspex](https://addons.mozilla.org/en-US/firefox/addon/dataspex/)

Once installed, open DevTools → Dataspex panel. Click the **+** icon and enter
`http://localhost:7117` (or your custom port) to connect to a JVM process.

For ClojureScript apps, the extension reads data from the in-process host
automatically — no URL entry is needed as long as Dataspex is loaded in the
ClojureScript build.

---

## Remote Inspector (ClojureScript → JVM Server)

A ClojureScript frontend can send its inspected data to a remote JVM Dataspex
server. This lets you view ClojureScript app state in a browser that does not
have the extension installed (e.g. Safari, mobile):

```clojure
;; In your ClojureScript app (dev namespace)
(require '[dataspex.core :as dataspex])

;; Connect to remote server — defaults to http://localhost:7117
(dataspex/connect-remote-inspector)

;; Or specify a host explicitly
(dataspex/connect-remote-inspector "http://192.168.1.42:7117")
```

On the JVM side, the server must already be running:

```clojure
;; On the JVM
(dataspex/start-server!)
```

The ClojureScript side will forward all render calls to the JVM server over HTTP.

---

## Inspect From Another Host / Mobile / Safari

To debug an app running on a phone or in Safari:

1. Start the JVM Dataspex server on a machine reachable from the device:
   ```clojure
   (dataspex/start-server!)
   ```
2. In your ClojureScript app, call:
   ```clojure
   (dataspex/connect-remote-inspector "http://192.168.1.100:7117")
   ```
3. Open `http://192.168.1.100:7117` in any browser to view the Dataspex UI.

No browser extension is required for this workflow.

---

## `inspect-remote` (Show Another Host's Data in Your UI)

`inspect-remote` makes the Dataspex UI fetch rendered data from *another*
Dataspex server and display it alongside local inspectors:

```clojure
;; Show data from a backend JVM process inside the ClojureScript devtools panel
(dataspex/inspect-remote "http://localhost:7117")

;; Remove it
(dataspex/uninspect-remote "http://localhost:7117")
```

This is how you get a unified view of both frontend and backend data in a
single Dataspex panel.
