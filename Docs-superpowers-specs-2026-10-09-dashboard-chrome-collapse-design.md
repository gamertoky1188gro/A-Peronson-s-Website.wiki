# Dashboard Chrome Collapse — Design (2026-10-09)

## 1. Goal
Add collapsible/expandable global NavBar + Footer on dashboard-type pages only, with manual toggle + scroll autohide.

## 2. Scope
- Routes: `/owner`, `/contracts`, `/leads`, `/verification` (`src/pages/OwnerDashboard.jsx`), `/agent` (`src/pages/AgentDashboard.jsx`), `/admin` (`src/pages/AdminPanel.jsx`), `/admin/governance` (`src/pages/AdminGovernance.jsx`).
- `src/App.jsx:504` currently fully hides chrome on `/admin*`. Admin pages opt back into collapsible chrome when their local toggle mounts; fallback stays fully hidden if the hook fails.
- No changes to `/feed`, profiles, `/chat`, `/call`, footer content, or nav links.

## 3. Architecture (Approach B: per-page toggles)
Each dashboard page owns its own collapse state. No shared shell component. Collapsing sets namespaced `body` classes (`chrome-nav-hidden`, `chrome-footer-hidden`) that hide the `src/App.jsx:527` NavBar and `src/App.jsx:549` Footer wrappers via CSS. Expanding removes the class. Body classes are removed on page unmount so state never leaks to other routes.

## 4. Components
- `usePageChrome(pageKey)` per-page hook: owns `navCollapsed` / `footerCollapsed` booleans, scroll-direction autohide flag, `localStorage` persistence under `chrome:<page>:nav` and `chrome:<page>:footer`.
- Header toggle buttons in each dashboard toolbar: "Hide nav" / "Hide footer" with `aria-expanded`.
- Floating pills rendered by the page when collapsed: fixed "Show nav" / "Show footer" buttons.

## 5. Data flow
Toggle click -> hook state update -> `localStorage.setItem` -> `document.body.classList.toggle` -> AppLayout CSS hides/shows NavBar/Footer. Scroll-down sets `autoHidden`, scroll-up clears it; manual `collapsed` always wins over `autoHidden`. Unmount clears both body classes.

## 6. Defaults and edge cases
- Both nav and footer start expanded; collapsed only from stored user choice.
- Keys namespaced per page (`chrome:owner:*`, `chrome:agent:*`, `chrome:admin:*`, `chrome:governance:*`).
- Hide is instant (`display:none`); no animation, so no reduced-motion handling needed.
- All toggle buttons keyboard-accessible with visible focus and `aria-expanded`.

## 7. Testing
- Manual per route: toggle nav, toggle footer, reload persists, scroll down hides / scroll up reveals, navigate away restores chrome.
- `npm run build` must pass. No new unit tests (UI-only, follows existing dashboard patterns).
