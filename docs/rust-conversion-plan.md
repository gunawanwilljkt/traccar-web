# Converting traccar-web (React/JS) to Rust

## Context

**traccar-web** is a production GPS tracking web frontend (~175 files, ~18,590 LOC) built with React 19, Redux Toolkit, Material-UI 7, MapLibre GL JS, and Vite. It communicates with a separate Java backend via REST API and WebSocket for real-time device tracking. The user wants to understand the steps to convert this codebase into Rust.

This is fundamentally a **browser-side SPA** -- it renders UI in the browser, displays interactive maps, handles real-time WebSocket data, and manages complex client state. Converting a web frontend to Rust is a substantially different challenge than converting a backend service.

---

## Four Approaches to "Converting to Rust"

### Approach A: Full Rust/WASM Frontend (Leptos, Dioxus, or Yew)

Replace the entire React/JS frontend with a Rust application compiled to WebAssembly using a Rust web framework.

| Aspect | Detail |
|--------|--------|
| **Effort** | 12-18 person-months |
| **Risk** | High |
| **Rust %** | 85-90% |
| **Pros** | Full Rust codebase, type safety, potential shared code with future Rust backend |
| **Cons** | No MUI equivalent exists, MapLibre GL JS must still be called via JS interop, 3-5x slower development velocity, immature ecosystem |

### Approach B: Full Rust Backend + SSR (Axum/Actix)

Replace both frontend AND backend with a Rust server rendering HTML pages.

| Aspect | Detail |
|--------|--------|
| **Effort** | 18-30 person-months |
| **Risk** | Very High |
| **Rust %** | 95% |
| **Verdict** | **Not recommended** -- wrong architecture for a real-time interactive map app. Maps and WebSocket updates still need client-side JS. |

### Approach C: Hybrid (Rust WASM modules + keep React UI)

Keep the React frontend but offload computation-heavy tasks (geofence geometry, data filtering, Excel export, coordinate conversion) to Rust/WASM modules.

| Aspect | Detail |
|--------|--------|
| **Effort** | 2-4 person-months |
| **Risk** | Low |
| **Rust %** | 5-15% |
| **Pros** | Minimal disruption, incremental, low risk, builds team expertise |
| **Cons** | App remains primarily JavaScript, limited performance gain (app is UI-bound, not compute-bound) |

### Approach D: Tauri Desktop Wrapper

Wrap the existing web app in a Tauri desktop app (Rust backend for native features, web frontend unchanged).

| Aspect | Detail |
|--------|--------|
| **Effort** | 1-4 person-months |
| **Risk** | Low |
| **Rust %** | 10-20% |
| **Pros** | Zero frontend changes, native desktop features (tray, notifications) |
| **Cons** | Frontend stays JavaScript, only produces a desktop app |

---

## Recommendation

**Start with Approach C (Hybrid)** to build Rust/WASM expertise with low risk. After 3-6 months, evaluate whether a full Approach A conversion is justified.

**If full conversion is the hard requirement**, use **Approach A with Leptos** (most mature Rust WASM framework). The detailed phases below cover this path.

---

## Full Conversion Plan (Approach A - Leptos)

### Phase 0: Foundation & MapLibre Proof-of-Concept (4-6 weeks)

**Goal**: Prove the hardest integration works before committing.

1. Set up Rust/WASM build pipeline with `trunk` or `wasm-pack`
2. Create `wasm-bindgen` bindings for MapLibre GL JS:
   - `Map` construction, `addSource`, `addLayer`, `removeSource`, `removeLayer`
   - `setData` on GeoJSON sources
   - Event handling (`on`/`off` for click, mouseenter, mouseleave)
   - Camera controls (`easeTo`, `fitBounds`, `resize`)
3. Build a proof-of-concept: Leptos component rendering a MapLibre map with markers
4. Establish project structure and proxy to Java backend (port 8082)

**GO/NO-GO gate**: If MapLibre integration is unworkable, reconsider Approach C.

**Critical file**: `src/map/core/MapView.jsx` -- MapLibre singleton initialization

### Phase 1: Core Infrastructure (4-6 weeks)

**Goal**: Build the systems every page depends on.

1. **State management** -- Leptos signals replacing Redux slices:
   - Port slices from `src/store/` (session, devices, events, geofences, groups, drivers, maintenances, calendars, errors)
2. **REST API client** -- typed HTTP client using `gloo-net` + `serde`:
   - Port `src/common/util/fetchOrThrow.js`
   - Define typed structs for all API entities (Device, Position, User, Server, Geofence, etc.)
3. **WebSocket client** -- port `src/SocketController.jsx`:
   - Connect to `/api/socket`, parse JSON, dispatch to state, auto-reconnect
4. **Routing** -- `leptos_router` with 40+ routes from `src/Navigation.jsx`
5. **i18n** -- port `src/common/components/LocalizationProvider.jsx`:
   - Load 48+ JSON translation files from `src/resources/l10n/`
   - RTL detection for Arabic, Hebrew, Persian
6. **Theming** -- CSS custom properties replacing MUI theme + Emotion:
   - Port palette from `src/common/theme/palette.js`
   - Port dimensions from `src/common/theme/dimensions.js`
   - Use Tailwind CSS or plain CSS (no Emotion equivalent in Rust)

### Phase 2: Component Library (6-8 weeks)

**Goal**: Build Rust equivalents of ~25-30 MUI components actually used.

No off-the-shelf MUI equivalent exists in the Rust ecosystem. Must build custom.

**Priority order** (by usage frequency):
1. **Layout**: PageLayout, Container, Paper, Box, Toolbar
2. **Forms**: TextField, Select/MenuItem, Checkbox, Button, IconButton
3. **Data display**: Table/TableHead/TableBody/TableRow/TableCell, Typography, Card
4. **Navigation**: BottomNavigation, Drawer, Menu, Link, Breadcrumbs
5. **Feedback**: Snackbar, Alert, CircularProgress, Dialog
6. **Surfaces**: Accordion, Tabs
7. **Utility**: Tooltip, Slider, responsive breakpoints

**Styling**: Tailwind CSS or CSS modules. Support light/dark mode, RTL.

**Icons**: Use Material Design Icons SVG set with a Leptos icon component.

### Phase 3: Authentication Flow (2-3 weeks)

**Goal**: Port login/registration pages.

**Pages to port**:
- `src/login/LoginPage.jsx` -- email/password, OpenID, TOTP 2FA
- `src/login/RegisterPage.jsx`
- `src/login/ResetPasswordPage.jsx`
- `src/login/ChangeServerPage.jsx`
- `src/login/LoginLayout.jsx`

### Phase 4: Main Dashboard & Map (6-8 weeks)

**Goal**: Port the core tracking view -- live map + device list.

**Key components** (from `src/main/` and `src/map/`):
- `MainPage.jsx` -- layout with sidebar, map, device list, events drawer
- All 27 map files -- positions, geofences, routes, camera, overlays, scale, notifications
- `DeviceList.jsx` -- virtualized list (replace `react-window` with custom virtual scroll)
- `StatusCard.jsx` -- device info popup (replace `react-rnd` with custom draggable)
- `BottomMenu.jsx` -- mobile navigation

**Map integration**: Each map component calls MapLibre GL JS via `wasm-bindgen` bindings from Phase 0.

### Phase 5: Settings/CRUD Pages (4-6 weeks)

**Goal**: Port all settings pages. They share a common CRUD pattern.

**Port the shared infrastructure first**:
- `src/settings/components/EditItemView.jsx` -- generic CRUD wrapper (used by 20+ pages)
- `src/settings/components/EditAttributesAccordion.jsx`
- `src/settings/common/` utilities

**Then port 25+ individual pages** (DevicePage, UserPage, GroupPage, GeofencePage, NotificationPage, DriverPage, MaintenancePage, CalendarPage, CommandPage, ComputedAttributePage, ServerPage, PreferencesPage, etc.)

### Phase 6: Reports (4-5 weeks)

**Goal**: Port all report pages.

**Components**:
- 12 report pages from `src/reports/`
- Shared report filter and column selector
- **Charting**: Replace Recharts with `plotters` (Rust) or JS interop to Chart.js
- **Excel export**: Replace ExcelJS with `rust_xlsxwriter` (works in WASM)

### Phase 7: Remaining Features (3-4 weeks)

- `ReplayPage.jsx` -- position playback with slider
- `GeofencesPage.jsx` -- geofence drawing (requires mapbox-gl-draw JS interop)
- `EmulatorPage.jsx`, `PositionPage.jsx`, `NetworkPage.jsx`, `EventPage.jsx`
- QR code generation (use `qrcode` Rust crate)

### Phase 8: PWA, Polish & Testing (3-4 weeks)

- Service worker and PWA manifest
- RTL language testing
- Dark mode testing
- Responsive layout testing
- WASM bundle size optimization (`wasm-opt -Oz`, LTO)
- Cross-browser testing
- Accessibility audit

---

## Biggest Risks

| Risk | Severity | Detail |
|------|----------|--------|
| **MapLibre GL JS interop** | CRITICAL | 27 map files must call JS via wasm-bindgen. Complex event handling, closure lifetime issues, opaque cross-boundary errors. |
| **No MUI equivalent** | HIGH | Must build ~30 components from scratch. Will be inferior in accessibility and polish initially. |
| **Development velocity** | HIGH | Rust WASM dev is 3-5x slower (compile times, verbose code, smaller community, worse debugging). |
| **Third-party library gaps** | MEDIUM | No Rust equivalents for: react-rnd, react-window, Recharts, react-qr-scanner. Need custom implementations or JS interop. |
| **Bundle size** | MEDIUM | WASM binary could be 500KB-1MB gzipped without careful optimization. |
| **Dual maintenance** | MEDIUM | During 10-14 month conversion, both codebases need maintenance if JS version is in production. |

### Rust crate replacements for JS libraries

| JS Library | Rust Crate |
|------------|-----------|
| `dayjs` | `chrono` |
| `wellknown` (WKT) | `wkt` |
| `@turf/circle` | `geo` |
| `@tmcw/togeojson` | `geojson` |
| `exceljs` | `rust_xlsxwriter` |
| `file-saver` | `web-sys` download API |
| `react-qr-code` | `qrcode` |

---

## Summary

| Approach | Timeline | Best For |
|----------|----------|----------|
| **C: Hybrid** | 2-4 months | Pragmatic first step, low risk |
| **A: Full Leptos** | 12-18 months | Full Rust conversion (high effort, high risk) |
| **D: Tauri** | 1-4 months | Desktop app use case |
| **B: Full SSR** | 18-30 months | Not recommended for this app |

The most critical decision point is Phase 0's MapLibre proof-of-concept. If that integration proves clean and maintainable, the full conversion is viable. If it's painful, the hybrid approach (C) is the better path.
