# Critical Path — App Store Connect listing

**Paste from this file only.** Every field App Store Connect asks for, in the order its pages
show them (written 2026-10-18 for build 3). Background stays in
[AppStoreConnect_AppInformation.md](AppStoreConnect_AppInformation.md),
[GameCenter_Setup.md](GameCenter_Setup.md) and the round-2 reply in
[AppReview_Uniqueness.md](AppReview_Uniqueness.md); where they disagree with this sheet, this
sheet wins. Check from the Aguach1leLabs repo:
`python3 scripts/listing_check.py ~/Desktop/DEVELOPMENTS/CMSimulator --live`.

## App Information

| Field | Value |
|---|---|
| Bundle ID | `com.aguach1leLabs.CriticalPath` |
| SKU | Already set on the existing record (it's been submitted twice; never make a second record) |
| Primary language | English (U.S.) |
| Primary category | Games (subcategories: Simulation, Strategy) |
| Secondary category | Business |
| Content rights | No, it does not contain, show, or access third-party content (all art generated for this app) |
| Age rating | 4+. Questionnaire: every content question "None", except a single text-only warehouse-injury event, which is at most "Infrequent/Mild" realistic violence; no simulated gambling (business risk isn't casino wagering) |

## Pricing and Availability

| Field | Value |
|---|---|
| Price | **$2.99 upfront (MX$69)**, no in-app purchases. That's the live price (Apple's lookup, 2026-11-24, as "CriticalPathSim"); this row said Free until 2026-11-28. Model: Paid |
| Availability | All countries and regions **except Vietnam** (Games category; Vietnam requires a local game licence) |

## App Privacy

| Field | Value |
|---|---|
| Privacy Policy URL | `https://enriquegalicia.github.io/Aguach1leLabs-pages/criticalpath/privacy.html` |
| Data collection | **Data Not Collected.** No account, no network calls of its own; Game Center scores go to Apple's own service; matches `PrivacyInfo.xcprivacy` |

## Listing: English (U.S.)

### Name
```text
Critical Path
```

### Subtitle
```text
Cash-flow business simulator
```

### Promotional Text
```text
Can you finish the job before the cash runs out? Build, launch or trade on a live critical path, and learn why profitable on paper isn't money in the bank.
```

### Description
```text
Critical Path is a business simulator built around one idea: every shortcut has a real cost, and profit is the only number that tells you whether you found it before it found you.

Run three completely different businesses, each with its own economy:

• Construction: deliver a building against a fixed budget and a hard deadline. The client pays by milestone, days behind the work, and holds back retention until handover, while your crew is paid every day whether or not it has work.
• Startup: take a company from nothing to an exit. Customers pay you, every funding round dilutes you, and every day before launch is growth you never get back.
• Import & Resale: buy abroad, sell on a marketplace, and find out where the margin really goes: fees, duty, the exchange rate, seasonal demand and payouts that arrive weeks later.

THE PATH
Every piece of work sits on a live schedule. The critical path glows; everything else shows how many days of float it has. The board tells you what is setting your finish date right now, and the one move that would change it.

PAID BEHIND THE WORK
Progress payments sit on the same timeline: the day each is certified, and the day the money actually lands.

THE CASH CURVE
Money out against money in, day by day. The gap between the lines is what your own capital and your credit line are carrying, and it is how profitable businesses go broke.

Six capability levers (Planning, Procurement, Quality, Risk, Communications, Training) behave differently in each business. The end-of-run debrief shows your whole cash curve, your final critical path and every line of the P&L. Each business has its own leaderboard, ranked on profit.

No subscriptions, no in-app purchases, no accounts. Play in English or Spanish.
```

### Keywords
```text
project schedule,gantt,cash flow,construction game,startup,economy,strategy,management,trading
```

### Support URL
```text
https://enriquegalicia.github.io/Aguach1leLabs-pages/criticalpath/support.html
```

### Marketing URL
```text
https://enriquegalicia.github.io/Aguach1leLabs-pages/criticalpath/marketing.html
```

### What's New
```text
Updated for iOS 27. Everything works as before, and your runs, scores and Game Center progress stay right where they are.
```

### Screenshots
`store-assets/iphone-6.3/en-*.png` → iPhone 6.3" · `store-assets/ipad-13/en-*.png` → iPad 13". Upload in file-name order.

## Listing: Spanish (Mexico)

### Name
```text
Critical Path: Ruta crítica
```

### Subtitle
```text
Simulador de flujo de caja
```

### Promotional Text
```text
¿Terminarás antes de quedarte sin efectivo? Construye, lanza o comercia sobre una ruta crítica viva y descubre por qué rentable en papel no es dinero en el banco.
```

### Description
```text
Critical Path es un simulador de negocios construido alrededor de una idea: cada atajo tiene un costo real, y la utilidad es el único número que te dice si lo encontraste antes de que él te encontrara a ti.

Dirige tres negocios completamente distintos, cada uno con su propia economía:

• Construcción: entrega un edificio con un presupuesto fijo y una fecha límite estricta. El cliente paga por hitos, días después del avance, y retiene un porcentaje hasta la entrega, mientras a tu cuadrilla se le paga todos los días, tenga trabajo o no.
• Startup: lleva una empresa de cero a su venta. Los clientes te pagan, cada ronda de inversión te diluye y cada día antes del lanzamiento es crecimiento que ya no regresa.
• Importación y reventa: compra en el extranjero, vende en un marketplace y descubre a dónde se va de verdad el margen: comisiones, aranceles, el tipo de cambio, la demanda de temporada y pagos que llegan semanas después.

LA RUTA
Cada tarea está en un calendario vivo. La ruta crítica brilla; todo lo demás muestra cuántos días de holgura tiene. El tablero te dice qué está fijando tu fecha de término en este momento y la única jugada que la cambiaría.

COBRAS DESPUÉS DEL TRABAJO
Las estimaciones de avance viven en la misma línea de tiempo: el día en que se certifica cada una y el día en que el dinero llega de verdad.

LA CURVA DE CAJA
Dinero que sale contra dinero que entra, día por día. La brecha entre las dos líneas es lo que cargan tu propio capital y tu línea de crédito, y es la razón por la que negocios rentables quiebran.

Seis palancas de capacidad (Planificación, Compras, Calidad, Riesgo, Comunicaciones, Capacitación) se comportan distinto en cada negocio. El análisis final muestra toda tu curva de caja, tu ruta crítica final y cada línea del estado de resultados. Cada negocio tiene su propia tabla de clasificación, ordenada por utilidad.

Sin suscripciones, sin compras dentro de la app, sin cuentas. Juega en español o en inglés.
```

### Keywords
```text
cronograma,gantt,flujo de efectivo,construcción,startup,economía,estrategia,gestión,obra,importar
```

### Support URL
```text
https://enriquegalicia.github.io/Aguach1leLabs-pages/criticalpath/support.html
```

### Marketing URL
```text
https://enriquegalicia.github.io/Aguach1leLabs-pages/criticalpath/marketing.html
```

### What's New
```text
Actualizada para iOS 27. Todo funciona como antes, y tus partidas, puntuaciones y progreso en Game Center se quedan donde están.
```

### Screenshots
`store-assets/iphone-6.3/es-*.png` · `store-assets/ipad-13/es-*.png`. The Spanish set shows the Spanish UI.

## Version

| Field | Value |
|---|---|
| Version | 1.1 (build 9, iOS 27 SDK; 1.0 is live since 2026-10-26). The same game as 1.0, rebuilt so the version can carry the new search results image; version created in Connect 2026-11-28 |
| Copyright | 2026 Aguach1leLabs |
| Release | Automatically release this version (portfolio default; the older doc suggested manual, which is fine too) |
| Game Center | On. Attach all five leaderboards to this version, by Leaderboard ID: `CP001` construction profit, `CP002` startup profit, `CP003` import profit, `CP004` cost master (low to high), `CP005` time master (low to high). Details: [GameCenter_Setup.md](GameCenter_Setup.md) |
| Export compliance | `ITSAppUsesNonExemptEncryption = false` is in Info.plist |

## App Review

| Field | Value |
|---|---|
| Sign-in required | No (no account exists) |
| Contact name | Enrique Galicia |
| Contact email | arq.enrique.galicia@gmail.com (the user, 2026-11-29) |
| Contact phone | Entered in App Store Connect (already on this record from earlier submissions) |
| Reply to the 4.3 rejection | Paste the round-2 reply from [AppReview_Uniqueness.md](AppReview_Uniqueness.md) into the Resolution Center |

### Notes
```text
Thank you for reviewing Critical Path. Here are the six items you asked for, in your order.

1. SCREEN RECORDING
Attached in this section (Attachment). Recorded on <<paste in Connect: the recording device and its iOS version>>, from a fresh install of this build. It starts on the Home Screen, launches the game, plays a Construction run to delivery, posts its score to Game Center (sandbox account), and starts a Startup run. Critical Path has no account of its own (no registration, login or account deletion; Game Center is Apple's and optional), no user-generated content and no in-app purchases: everything is available immediately.

2. PURPOSE AND AUDIENCE
A business simulator for teens and adults who want to understand how businesses really run out of cash: students, people starting a company or a project, and strategy-game players. Each of three businesses (Construction, Startup, Import & Resale) has its own economy and a live schedule whose critical path sets the finish date; where every shortcut has a real cost and profit is the only score. It teaches cash flow, deadlines and trade-offs by playing them.

3. HOW TO USE IT (no login, nothing to buy)
Pick a business (Construction, Startup or Import & Resale) and start a run. To see Game Center leaderboards during review, sign in to a Sandbox Apple Account in the device's Settings first; otherwise leaderboard submission silently does nothing by design (Settings › Diagnostics › Game Center shows the status). An insolvent (bankrupt) run posts no score on purpose; deliver a run to see a submission.

4. EXTERNAL SERVICES
Apple Game Center only (optional). No servers of our own, accounts, analytics, ads, tracking, payments or AI services.

5. REGIONS
Not offered in Vietnam (a Games-category app there needs a local game licence). Everywhere else the same game and content, in English and Spanish.

6. REGULATED INDUSTRY AND THIRD-PARTY MATERIAL
Not applicable: a game, not financial, investment or business advice. Companies, clients and events are fictional (one text-only warehouse-injury event, no images). The economies, texts and art are our own; there is no protected third-party material.

OTHER NOTES
This update changes no features: it is the same game as the live 1.0, rebuilt with the iOS 27 SDK as 1.1, with new App Store images (a search results image).
```

### Attachment: the screen recording
Uploaded under App Review Information › Attachment, with every submission. How to record: [APP_REVIEW_2_1_INFORMATION.md](https://github.com/enriquegalicia/Aguach1leLabs/blob/develop/APP_REVIEW_2_1_INFORMATION.md#the-screen-recording).

| # | Do this | Shows Apple |
|---|---|---|
| 1 | On the Home Screen, start Screen Recording, then tap Critical Path's icon | The recording starts with launching the app |
| 2 | Choose Construction and start a run | The first business |
| 3 | Play decisions to delivery (or a shortened run): budget, crew, milestones | The core game |
| 4 | On delivery, the score posts; open the Game Center leaderboard (sandbox account) | Optional leaderboards |
| 5 | Settings › Diagnostics › Game Center | The diagnostics the notes mention |
| 6 | Start a Startup run | A second economy |
| 7 | Stop the recording from Control Center | — |
