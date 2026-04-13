# MFE Pattern — How to host Repo B's GUI inside Repo A's GUI (no iframes, no Module Federation)

## Goal

Allow Repo A (the "host" GUI) to load and display Repo B's React UI inline — within the same browser page, same session cookies, no iframes.

---

## The Pattern: Global Window Mounting

Each guest app exposes two functions on the global `window` object. The host injects the guest's JS bundle as a `<script>` tag, then calls those functions to mount and unmount the guest app on demand.

No webpack changes. No shared-dependency coordination. No iframes. Each app remains fully self-contained.

---

## Changes needed in Repo B (the guest)

Repo B needs a thin adapter in its entry point (`src/index.tsx` or `src/index.js`).

### 1. Expose mount/unmount functions on `window`

Add the following to Repo B's entry file. Replace `RepoB` with a name that is unique and consistent (PascalCase, no spaces):

```tsx
let reactRoot = null;

window['renderRepoB'] = (containerId, _history) => {
  const container = document.getElementById(containerId);
  if (!container) return;
  reactRoot = ReactDOM.createRoot(container);   // React 18
  // For React 17: ReactDOM.render(<App />, container)
  reactRoot.render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  );
};

window['unmountRepoB'] = (_containerId) => {
  if (reactRoot) {
    reactRoot.unmount();
    reactRoot = null;
  }
};
```

### 2. Guard the standalone auto-mount

Repo B's existing code probably calls `ReactDOM.render(...)` or `ReactDOM.createRoot(...).render(...)` unconditionally. Wrap it so it only runs when NOT loaded by the host:

```tsx
const currentScript = document.currentScript;
const isHosted = currentScript?.dataset?.mfeHosted === 'true';

if (!isHosted) {
  window['renderRepoB']('root');
}
```

Without this guard, when the host injects Repo B's bundle it will immediately try to mount itself onto the host's `#root` div — causing a React root collision.

That is the only change required in Repo B.

---

## Changes needed in Repo A (the host)

### 3. Add a `MicroFrontend` loader component

Create `src/MicroFrontend.tsx` in Repo A:

```tsx
import React, { useEffect, useRef, useState } from 'react';

const MicroFrontend = ({ name, host, history }) => {
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const wrapperRef = useRef(null);
  const sandboxContainerRef = useRef(null);
  const mountedRef = useRef(false);

  useEffect(() => {
    mountedRef.current = true;

    const guestDiv = document.createElement('div');
    guestDiv.id = `${name}-container`;
    sandboxContainerRef.current = guestDiv;
    if (wrapperRef.current) wrapperRef.current.appendChild(guestDiv);

    const renderApp = () => {
      if (!mountedRef.current) return;
      setLoading(false);
      const renderFn = window[`render${name}`];
      if (typeof renderFn === 'function') {
        renderFn(guestDiv.id, history);
      } else {
        setError(`render${name} not found on window`);
      }
    };

    if (document.getElementById(`mfe-main-${name}`)) {
      renderApp();
      return;
    }

    fetch(`${host}/asset-manifest.json`)
      .then(res => { if (!res.ok) throw new Error(`HTTP ${res.status}`); return res.json(); })
      .then(manifest => {
        const entrypoints = manifest.entrypoints ?? [];

        entrypoints.filter(ep => ep.endsWith('.css')).forEach(ep => {
          const id = `mfe-${name}-${ep.replace(/\W/g, '-')}`;
          if (document.getElementById(id)) return;
          const link = document.createElement('link');
          link.id = id; link.rel = 'stylesheet';
          link.href = `${host}/${ep.replace(/^\//, '')}`;
          document.head.appendChild(link);
        });

        const jsEps = entrypoints.filter(ep => ep.endsWith('.js'));
        let loaded = 0;
        jsEps.forEach((ep, i) => {
          const isLast = i === jsEps.length - 1;
          const id = isLast ? `mfe-main-${name}` : `mfe-${name}-${ep.replace(/\W/g, '-')}`;
          if (document.getElementById(id)) { loaded++; if (loaded === jsEps.length) renderApp(); return; }
          const script = document.createElement('script');
          script.id = id;
          script.src = `${host}/${ep.replace(/^\//, '')}`;
          script.dataset.mfeHosted = 'true';
          script.onload = () => { loaded++; if (loaded === jsEps.length) renderApp(); };
          script.onerror = () => { setLoading(false); setError(`Failed to load ${ep}`); };
          document.head.appendChild(script);
        });
      })
      .catch(err => { setLoading(false); setError(String(err)); });

    return () => {
      mountedRef.current = false;
      const unmountFn = window[`unmount${name}`];
      if (typeof unmountFn === 'function') unmountFn(guestDiv.id);
      guestDiv.remove();
      sandboxContainerRef.current = null;
    };
  }, [name, host]);

  if (error) return <div style={{color:'red',padding:'1rem'}}>{error}</div>;
  return (
    <div ref={wrapperRef}>
      {loading && <div>Loading {name}…</div>}
    </div>
  );
};

export default MicroFrontend;
```

### 4. Configure the Apache reverse proxy

Because we already have Apache reverse proxies in place, no dev proxy configuration is needed inside Repo A's codebase. The Apache RP simply needs a rule to forward Repo B's path prefix to Repo B's origin. A minimal example:

```apache
ProxyPass        /repob/  http://repob-server/
ProxyPassReverse /repob/  http://repob-server/
```

This means the browser can reach Repo B's assets and `asset-manifest.json` at `/repob/` without any CORS issues — both apps are served under the same domain from the browser's perspective.

Coordinate with whoever manages the Apache config to get this rule added. The path prefix (`/repob/`) must match what you put in `manifest.json` in the next step.

### 5. Add a runtime registry file

Create `public/manifest.json` in Repo A:

```json
[
  {
    "name": "RepoB",
    "url": "/repob",
    "base": "/sandbox/repob"
  }
]
```

The `name` value must exactly match the suffix used in `window['renderRepoB']` / `window['unmountRepoB']`.

The `url` value is the path the browser uses to reach Repo B — in this case the path the Apache RP exposes. The `MicroFrontend` component will fetch `${url}/asset-manifest.json` to discover Repo B's JS and CSS bundles.

### 6. Render the guest on a route in Repo A

In Repo A's router, load the manifest and render `<MicroFrontend>`:

```tsx
import MicroFrontend from './MicroFrontend';

// After fetching manifest.json and finding the RepoB entry:
<Route path="/sandbox/repob/*" element={
  <MicroFrontend name="RepoB" host={repoBEntry.url} />
} />
```

---

## Summary checklist

- [ ] Repo B: add `window['renderRepoB']` and `window['unmountRepoB']` to its entry file
- [ ] Repo B: guard its existing auto-mount with the `isHosted` check on `document.currentScript.dataset.mfeHosted`
- [ ] Repo A: create `src/MicroFrontend.tsx` (the loader component above)
- [ ] Apache RP: add a `ProxyPass` rule so that `/repob/` forwards to Repo B's origin
- [ ] Repo A: create `public/manifest.json` with a `{ name, url, base }` entry for Repo B pointing at the RP path
- [ ] Repo A: add a route that renders `<MicroFrontend name="RepoB" host={...} />`
- [ ] Start both apps; navigate to Repo A's `/sandbox/repob` route — Repo B should load inline

---

## Key technical reasons for design decisions

- **No iframes**: SSO session cookies (e.g. SiteMinder) are scoped to the top-level document. An iframe on a different origin — or even same-origin with strict cookie settings — will not inherit the session. Script injection into the same document shares the cookie automatically.
- **No Module Federation**: MF requires webpack config changes in both repos, coordinated shared-library version pinning, and a build-time coupling. This approach needs no build changes in Repo A at all, and only a tiny runtime adapter in Repo B.
- **Apache RP handles routing**: Because both apps sit behind the same Apache reverse proxy, the browser sees a single origin. No CORS headers are needed, and the SSO cookie is shared naturally.
- **Detached guest div**: The guest's React root must live in a `div` that Repo A's React reconciler never manages. If React owns the div, it will call `removeChild` on the guest's DOM nodes during reconciliation (e.g. on navigation), crashing both apps.
- **`data-mfe-hosted` marker**: Set on the injected `<script>` tag. The guest reads `document.currentScript.dataset.mfeHosted` at module evaluation time to skip its standalone auto-mount. This is the only reliable synchronous way to detect hosted mode before any async code runs.
