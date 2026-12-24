# Home Assistant Systems Studio

A custom Home Assistant dashboard card for designing and monitoring electrical, energy, and hydraulic systems. Create diagrams, connect equipment, display Home Assistant entities, and visualize live power or fluid flows.

## Install through HACS

1. Open **HACS** in Home Assistant.
2. Add this GitHub repository as a **custom repository**, category **Dashboard**.
3. Install **Home Assistant Systems Studio**.
4. Refresh the browser.
5. Add the card to a test dashboard. A starting configuration is:

```yaml
type: custom:ha-systems-studio
layout_mode: custom
studio_readonly: true
```

HACS normally registers the JavaScript resource automatically. If it does not, add a **JavaScript module** resource with the URL:

```text
/hacsfiles/ha-systems-studio/ha-systems-studio.js
```

Do not add a duplicate resource if HACS has already registered one.

## Usage

Open the card editor to create and arrange equipment, bind Home Assistant entities, and draw electrical or hydraulic connections. In the properties panel, configure data sources individually for each device. The current electrical model supports measured values from HA, explicitly enabled test values and calculated values where appropriate.

Power balance is an informational visualization, not a control system. Data marked unavailable is not treated as zero. Some hybrid/DC and editor features are still under development; verify measurements against actual devices.

**Safety:** The card defaults to read-only control behavior (`studio_readonly: true`). Enable original control actions only after separately verifying their behavior and permissions. Do not test service calls on operating equipment.

## Updates

For development builds, choose the repository's default `main` branch in HACS and use **Redownload / Pobierz ponownie**. Refresh the browser after updating. HACS may cache the JavaScript bundle.

Installed development build: **0.4.148-dev**.

## Historia aktualizacji

<!-- HASS-STUDIO-CHANGELOG-BEGIN -->
<!-- HASS-STUDIO-SOURCE: 08610acfba76e48ff9bda3d7cb76aa395a68dfd7 -->

### 0.4.148-dev — od 0.4.145-dev

**Poprawki**
- complete stage 19F.6G shared-source quality audit

**Pozostałe zmiany**
- 19F.6F: unify physical device selection geometry
- 19F.6E: close legacy add-entity paths for reviewed devices
- 19F.6E: audit unified source contract across all device variants

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.145-dev — od 0.4.143-dev

**Nowe funkcje**
- add configured independent readout calculation methods (19F.6D)
- unify additional source editor and migrate native mirrors (19F.6C)

**Poprawki**
- preserve exact temperature difference for equivalent units

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.143-dev — od 0.4.142-dev

**Nowe funkcje**
- unify native measurements, migration and outline (19F.6B.4)

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.142-dev — od 0.4.138-dev

**Nowe funkcje**
- unify native measurements, migration and outline (19F.6B.3)

**Refaktoryzacja**
- unify remaining native equipment and boiler sources (19F.6B.2)
- unify device source forms and reviewed migration (19F.6B)

**Pozostałe zmiany**
- 19F.6A: unify source labels and validate readout unit dimensions

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.138-dev — od 0.4.137-dev

**Pozostałe zmiany**
- 19F.5D: unify device and independent readout source modes

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.137-dev — od 0.4.136-dev

**Pozostałe zmiany**
- 19F.5C: retire legacy readout source editing while preserving migration

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.136-dev — od 0.4.135-dev

**Pozostałe zmiany**
- 19F.5B: expose shared automatic readout source editor and explicit migration

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.135-dev — od 0.4.134-dev

**Pozostałe zmiany**
- 19F.5A: unify independent readout source resolution

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.134-dev — od 0.4.131-dev

**Pozostałe zmiany**
- 19F.3C: use shared signed grid observation in energy balance and inspector
- 19F.3B: shared complete-source calculations, visible provenance and electrical metric forms
- 19F.3: unify electrical source observations and preserve graph boundaries

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.131-dev — od 0.4.130-dev

**Refaktoryzacja**
- centralize source resolution policy with compatibility bridge (19F.2)

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.130-dev — od 0.4.130-dev

**Dokumentacja, testy i narzędzia**
- audit source resolution and define 19F migration gates

**Do przetestowania ręcznie w Home Assistant**
- Brak zmian w kodzie karty; nie jest wymagany nowy odbiór funkcjonalny HA.

---

### 0.4.130-dev — od 0.4.129-dev

**Nowe funkcje**
- unify distribution board inspector and readouts (19E)

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.129-dev — od 0.4.125-dev

**Nowe funkcje**
- integrate native readouts, history and explicit panel migration (19D)
- add grouped HA/TEST inspector and validation (19C)
- resolve typed HA TEST and calculated observations (19B)
- define meter parameters and compatible configuration (19A)

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.125-dev — od 0.4.124-dev

**Poprawki**
- 18A.17F harden TEST observation quality and final regression gate

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.124-dev — od 0.4.123-dev

**Nowe funkcje**
- review and migrate legacy device TEST values explicitly (18A.17E)

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.123-dev — od 0.4.121-dev

**Nowe funkcje**
- select HA and optional TEST independently per device metric (18A.17D)
- 18A.17C empty TEST defaults for newly created devices

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.121-dev — od 0.4.120-dev

**Pozostałe zmiany**
- 18A.17B: unify validated observation source selection

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.120-dev — od 0.4.119-dev

**Pozostałe zmiany**
- 18A.16.6F.4: optional alarm release hysteresis and remove readout TEST editor

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.119-dev — od 0.4.116-dev

**Nowe funkcje**
- unify alarm inspector and preserve value colors during alarms
- unify fixed and interval alarm validation and hysteresis

**Poprawki**
- preserve both explicit migration orders without backup collision
- pass comparison field path into shared alarm inspector

**Pozostałe zmiany**
- 18A.16.6F.3: archive and normalize legacy alarm message colors explicitly

**Dokumentacja, testy i narzędzia**
- assert normalized legacy alarm color in both palette inputs

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.116-dev — od 0.4.114-dev

**Nowe funkcje**
- consolidate value appearance and explicitly migrate legacy visual settings
- integrate explicit value interval colors and alarms into shared SVG

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.114-dev — od 0.4.113-dev

**Nowe funkcje**
- configure explicit value color intervals in appearance inspector

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.113-dev — od 0.4.112-dev

**Nowe funkcje**
- evaluate independent interval alarms with scoped hysteresis

**Dokumentacja, testy i narzędzia**
- uniquely instrument legacy scale signature alongside interval alarms

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.112-dev — od 0.4.110-dev

**Nowe funkcje**
- evaluate explicit step and smooth readout value intervals
- define explicit readout value intervals and pinned comparison units

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.110-dev — od 0.4.103-dev

**Nowe funkcje**
- integrate universal color scales and alarm geometry into SVG
- configure universal readout scales and alarms in inspector
- evaluate shared readout scale alarms and localized descriptions
- evaluate universal readout step and smooth color scales
- define optional universal readout color scale and alarm model

**Poprawki**
- close 18A audit with HA availability and malformed unit safeguards

**Wydajność**
- audit active readout scales and harden visual alarm rendering

**Dokumentacja, testy i narzędzia**
- scope active-scale instrumentation to owning source modules
- correctly isolate SVG readout layer in compatibility regression
- recognize exact reviewed scale action in controller fingerprint gate

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.103-dev — od 0.4.102-dev

**Nowe funkcje**
- finish legacy panel history bindings and add native history regression gate
- heating history targets and isolate multi-metric SVG clicks
- bind storage EV building grid radiator and manifold readings to HA history
- native HA history for universal readouts and inverter MPPT metrics

**Poprawki**
- align heating history targets with displayed metrics and isolate nested actions

**Dokumentacja, testy i narzędzia**
- load actual history policy dependencies in isolated stage12 runtime
- require history context for gas and modular tank renderers
- exercise actual history click handlers and guard versioned entity actions
- recognize isolated primary history bindings in canvas smoke test

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.102-dev — od 0.4.101-dev

**Nowe funkcje**
- 18A.15.6A reuse wire palette for readouts and highlight diagnostic errors

**Dokumentacja, testy i narzędzia**
- verify actual shared wire palette instead of old inspector source location
- load shared metric form in isolated connection inspector tests
- apply reviewed diagnostic parity to large-layout performance gates
- share narrowly scoped diagnostic parity across historical viewer gates
- allow only reviewed versioned warning-list changes in viewer parity

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.101-dev — od 0.4.97-dev

**Nowe funkcje**
- 18A.15.4 optional conversion efficiency and AC estimate provenance
- 18A.15.3 share versioned inverter AC estimates across balance and readouts

**Poprawki**
- audit AC charge policy for disconnected paths and authoritative measurements
- 18A.15.5A require explicit AC battery charging permission and reject false zero DC flows
- 18A.15.5 separate inverter activity and independently observed DC storage flow
- 18A.15.1 migrate historical test alias explicitly

**Dokumentacja, testy i narzędzia**
- audit explicit inverter API additions and exercise efficiency inspector controls
- instrument historical and current flow signatures without weakening counters
- verify migration card type contract for production and historical alias

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.

---

### 0.4.97-dev — od 0.4.68-dev

**Nowe funkcje**
- 18A.14 improve readout ergonomics and keyboard accessibility
- 18A.13 explicit atomic editor readout migration
- 18A.12 native EV readout migration and scoped panel replacement
- 18A.11 inverter readout adapter and version-scoped panel replacement
- 18A.10 transactional readout migration foundation
- 18A.9 independent readout and appearance clipboard
- 18A.8 universal progressive readout inspector
- 18A.7 independent designer readout selection and drag
- 18A.6 independent readout geometry and preserved electrical port frames

**Poprawki**
- align geometry regression gate and harden inverter migration edge cases
- complete 18A.10 persistent panel migration and transitional readout append
- retain explicit inspector dependency gate with clipboard defaults
- restore inspector syntax, scope disclosure state and clear field errors
- preserve cursor contract and flush final readout pointer coordinates
- deterministic Polish readout decimal separator in minimal ICU environments
- safely render missing converter efficiency and SOC; reproduce historical failure
- reject ambiguous IDs and bound splitter lifecycle resources
- restore card lifecycle and reject malformed layout records safely

**Refaktoryzacja**
- isolate editor routing from inherited card adapter
- order module initialization and bind core dependencies explicitly
- isolate diagnostic configuration from presentation
- separate storage data model and SVG renderer
- separate inverter model from SVG renderer
- extract electrical wiring geometry from logical topology
- centralize compatibility policy and single production render hook
- consolidate electrical escaping and shared viewer labels
- centralize numeric policies and precision; fix grid test dependency
- centralize electrical optional values and entity IDs without semantic changes
- share viewer camera and observer lifecycle
- share custom viewer presentation while preserving legacy empty behavior

**Wydajność**
- 18A.15 reuse effective readouts and bound text sanitation; add quality gates
- lazy per-editor entity metadata index and bounded search
- isolate drag drafts and repaint indexed SVG once per frame
- share normalized layout and flow within a single render
- skip electrical solver for disabled diagnostics

**Pozostałe zmiany**
- 18A.5: load readout dependencies in source-only regression fixtures and reuse formatters
- 18A.5: shared passive SVG readout layer and per-instance visual state
- 18A.4: optional visual threshold rules and isolated hysteresis state
- 18A.3: harden numeric provenance and verify real AC/DC scope isolation
- 18A.3: shared typed readout resolver and scoped existing balance observations
- 18A.2: harden saved identity and exercise history and inactive readout parity
- 18A.2: introduce lossless universal readout model and regression gates

**Dokumentacja, testy i narzędzia**
- cover migration launcher callbacks and independent editor bootstrap
- compare signed zero as equivalent SVG coordinates
- synchronize 18A.11 development version metadata
- classify explicit readout inspector escaping dependencies
- load shared geometry dependencies in isolated connection and wire fixtures
- check extracted pellet geometry in its new owner
- retain historical outline assertions after shared geometry extraction
- preserve existing legacy DC migration graph count and require zero resolver overhead
- recognize exact 18A.2 readout copy change in controller integrity gate
- finalize 18A.1 scope and retain schema v1
- audit 18A.1 universal readouts and proposed migration contract
- use first historical analyzer revision and verify identical runtime baseline
- close architecture audit with historical inventory and compatibility gate
- verify cumulative electrical architecture and headless solver parity
- cover historical diagnostic crash even with balance disabled
- load diagnostic configuration in legacy VM fixtures (2/2)
- load diagnostic configuration in legacy VM fixtures (1/2)
- update render harnesses and developer preview
- migrate geometry consumers in regression harnesses without relaxing assertions
- classify existing layout readout-scale dependency
- inventory architecture and guard module dependencies
- cumulative pre-J3 quality gate and audit notes
- verify compatibility matrix and automatic Warmwasser parity
- update compatibility harnesses for independent policy and render ownership
- compare helper semantics with production baseline and bump version
- ... i 14 dalszych zmian

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Porównać bilans AC/DC oraz kierunki przepływów z poprzednią wersją.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.68-dev — od 0.4.67-dev

**Poprawki**
- create v1 blank projects by default, migrate pristine legacy and show empty-state artwork

**Dokumentacja, testy i narzędzia**
- mock native legacy editor setConfig contract
- assert preserved legacy editor identity
- cover v1 stub, legacy empty migration and placeholder; sync version 0.4.68-dev

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.67-dev — od 0.4.66-dev

**Refaktoryzacja**
- bootstrap Systems Studio designer independently of Warmwasser editor

**Dokumentacja, testy i narzędzia**
- inspect independent runtime alongside compatibility adapter in regression suites B
- inspect independent runtime alongside compatibility adapter in regression suites A
- verify standalone bootstrap and retain legacy migration; bump 0.4.67-dev
- switch legacy harnesses to independent designer bootstrap and enforce dependency boundary

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.66-dev — od 0.4.65-dev

**Refaktoryzacja**
- extract original classic pump, valve, sensor SVG functions

**Dokumentacja, testy i narzędzia**
- verify exact SVG accessories and legacy editor/migration; bump 0.4.66-dev

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.65-dev — od 0.4.63-dev

**Refaktoryzacja**
- extract byte-identical classic solar collector SVG
- extract byte-identical classic boiler SVG into standalone module

**Dokumentacja, testy i narzędzia**
- classify solar dependency injection without unused upstream esc
- verify exact classic solar, state isolation and version bump
- require elimination of free legacy SVG escape dependency
- lock classic boiler SVG and verify variant/hysteresis contract; bump 0.4.64-dev

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.63-dev — od 0.4.62-dev

**Refaktoryzacja**
- extract unchanged classic tank and shared temperature badge SVG

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.62-dev — od 0.4.61-dev

**Refaktoryzacja**
- share SVG defaults, language and exact animation CSS across viewers

**Dokumentacja, testy i narzędzia**
- load SVG animation CSS before canvas in connection harnesses
- preserve exact SVG animation CSS, migration and deterministic build
- load shared SVG contract before legacy adapter in isolated VM tests
- load shared SVG defaults in standalone icon preview
- load extracted animation modules in standalone test harnesses

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.61-dev — od 0.4.59-dev

**Poprawki**
- resolve HA locale before first editor render and refresh delayed locale

**Refaktoryzacja**
- extract shared designer controller without rewriting SVG or AC/DC

**Dokumentacja, testy i narzędzia**
- retain stage13/14 UI assertions after controller extraction
- align static and runtime contracts with extracted controller module
- load controller in runtime harness and classify injected dependencies
- preserve designer behavior and bump 0.4.61-dev
- cover first-render locale and preserve deterministic dev bundle

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.59-dev — od 0.4.58-dev

**Refaktoryzacja**
- route editor by version under single card type

**Dokumentacja, testy i narzędzia**
- instantiate registered custom elements in DOM mock
- explicitly inventory stage14.1 legacy router boundary
- ensure version-routing and no forced fullscreen; bump dev build

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.58-dev — od 0.4.57-dev

**Nowe funkcje**
- guarded migration action and automatic standalone designer launch

**Dokumentacja, testy i narzędzia**
- validate migration, version bundle and document HA acceptance

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.57-dev — od 0.4.56-dev

**Nowe funkcje**
- introduce independent visual editor sharing existing designer

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.56-dev — od 0.4.55-dev

**Nowe funkcje**
- render existing SVG and HA state in independent opt-in card

**Dokumentacja, testy i narzędzia**
- initialize HA context for second card in isolation scenario

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.55-dev — od 0.4.54-dev

**Nowe funkcje**
- introduce independent opt-in test card and dev compatibility notice

**Dokumentacja, testy i narzędzia**
- derive future version fixture from current dev version

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.

---

### 0.4.54-dev — od 0.4.53-dev

**Poprawki**
- restore physical AC/DC port editor to inverters and storage

**Dokumentacja, testy i narzędzia**
- use complete generic device fixtures for port inspector
- cover restored AC/DC ports and release version 0.4.54-dev

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.53-dev — od 0.4.48-dev

**Poprawki**
- preserve legacy manual AC on save and respect explicit disabled TEST
- unify inverter AC HA/TEST priority and migrate legacy manual intent
- rerender card when watched HA units or state change
- isolate Warmwasser hysteresis per card and editor instance
- dispose card and editor resources on detach, rebuild, reconnect
- permit bounded SVG x/y geometry used by manifold flowmeters
- avoid newline after return in SVG paint validation
- keep SVG transform validator return expression on one line
- allowlist safe bindings for owned SVG templates

**Dokumentacja, testy i narzędzia**
- require all six architecture and HA quality gates in main CI
- supply HA state watcher in isolated-card harness
- supply state watch dependency in lifecycle harness
- correct unavailable collector state regex assertion
- verify viewer toolbar before state-aware canvas invocation
- accept explicit graphics state in canvas renderer contract

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.
- Sprawdzić wyświetlanie SVG, animacje i połączenia urządzeń.

---

### 0.4.48-dev — od 0.4.47-dev

**Refaktoryzacja**
- isolate legacy inverter config adapter and freeze roundtrip contract

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.47-dev — od 0.4.46-dev

**Refaktoryzacja**
- remove dead built-in inverter diagnostic row editors

**Dokumentacja, testy i narzędzia**
- scope removed-field assertions to inverter handler

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.46-dev — od 0.4.45-dev

**Poprawki**
- interpret inverter operating status without altering AC power

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.45-dev — od 0.4.43-dev

**Poprawki**
- require explicit TEST activation for new inverter telemetry

**Refaktoryzacja**
- validate inverter telemetry TEST values from field metadata

**Do przetestowania ręcznie w Home Assistant**
- Po ponownym pobraniu w HACS sprawdzić załadowanie karty i brak błędów konsoli.
- Sprawdzić edycję właściwości, zapis konfiguracji i ponowne otwarcie projektu.
- Sprawdzić falownik: encje HA, TEST 0/puste, MPPT oraz odczyty SVG.

---

### 0.4.43-dev — od 0.4.43-dev

**Nowe funkcje**
- generate traceable changelog from last GitHub publication

**Dokumentacja, testy i narzędzia**
- verify history-based changelog and safe publisher import

**Do przetestowania ręcznie w Home Assistant**
- Brak zmian w kodzie karty; nie jest wymagany nowy odbiór funkcjonalny HA.
<!-- HASS-STUDIO-CHANGELOG-END -->

## Package layout

- `dist/ha-systems-studio.js` — complete browser-ready card, including bundled SVG illustrations
- `hacs.json` — HACS metadata
- `LICENSE` — applicable MIT license and attribution
- `VERSION` — distribution build version

All files needed by Home Assistant are included in this repository. No source checkout, Python, Node.js or build step is required to install the card.

## License

Distributed under the MIT license (see [LICENSE](LICENSE)). The bundle incorporates licensed material originally from Warmwasser Schema Card; the original license notices are retained.
