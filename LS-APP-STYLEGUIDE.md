# LS App – Styleguide & Vorlage

Gemeinsamer Design- und Code-Standard für meine Single-File-Tools
(`index.html`, Vanilla JS, kein Build, kein Backend, GitHub Pages).

**Benutzung:** Diese Datei in den Ordner einer App legen und Claude damit
beauftragen. Claude prüft die App gegen diesen Standard und passt alles Offene
an – Design-Tokens, Hintergrund-Muster, Beschreibungs-Accordions, Code-Style.

Referenz-Apps (vollständig umgesetzt): **seo-tool**, **dns-lookup**, **placeholder-generator**.

---

## Auftrag an Claude

Wenn diese Datei im App-Ordner liegt, führe für `index.html` dieser App aus:

1. **Design-Tokens** (`:root`) auf den Standard unten bringen (identische Werte).
2. **Hintergrund-Muster** (`body::before`) einbauen, falls es fehlt. `body` braucht `position: relative`.
3. **Schrift** auf DM Serif Display (H1) + DM Sans (UI) bringen, Werte/Code in Mono.
4. **Beschreibungs-Accordion(s)** ergänzen: mindestens ein `<details class="faq">`,
   das erklärt, was die App tut und was die wichtigen Felder/Optionen bedeuten.
   Mehrere Accordions, wenn es thematisch Sinn ergibt (siehe seo-tool: „Richtwerte & Erklärungen").
5. **Komponenten** (card, button, chips) am Standard unten ausrichten, ohne Funktion zu brechen.
6. **Code-Style** prüfen (Abschnitt 4): Tabs, Spaces in Parens, `});`, Vanilla JS.
7. **Nicht** die Kernfunktion der App umbauen – nur Optik, Struktur und Beschreibung.

Vorgehen: erst `index.html` lesen, Ist-Zustand gegen den Standard abgleichen,
nur die offenen Punkte ändern, dann lokal (`python3 -m http.server`) sichten.

> **Ausnahme:** Die `dayz-*`-Tools nutzen bewusst ein eigenes (Game-)Styling und
> fallen nicht unter diesen Standard – vor einer Angleichung nachfragen.

---

## 1. Design-System (LS-CI)

Dark Theme, Akzent Gold `#d4a55a`. Die Tokens sind über alle Apps identisch.

### Tokens

```css
:root {
	--bg: #1a1d23;
	--surface: #22262e;
	--surface-2: #2a2f39;
	--border: #333844;
	--accent: #d4a55a;
	--accent-dim: rgba( 212, 165, 90, 0.15 );
	--green: #6abf69;
	--red: #e06c6c;
	--text: #e8eaf0;
	--text-dim: #8a909e;
	--radius: 10px;
}
```

| Token | Einsatz |
|---|---|
| `--bg` | Seitenhintergrund |
| `--surface` / `--surface-2` | Karten / Inputs, Chips |
| `--border` | Rahmen, Trennlinien |
| `--accent` | H1, Buttons, aktive Zustände, Links in Werten |
| `--green` / `--red` | ok / Fehler (Status, Badges) |
| `--text` / `--text-dim` | Haupttext / Labels, sekundär |
| `--radius` | Karten-Radius (Buttons/Inputs nutzen 6px) |

### Typografie

DM Serif Display für Headlines, DM Sans für Fließtext/UI, technische Ausgaben
in Mono. Google-Fonts-`@import`:

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@400;600;700&display=swap');
```

- **H1:** `'DM Serif Display', Georgia, serif` – `2rem`, `font-weight: 400`, Farbe `--accent`
- **Fließtext/UI:** `'DM Sans', system-ui, sans-serif`
- **Werte / Code / technische Ausgaben:** `ui-monospace, 'SF Mono', Menlo, Consolas, monospace`

**Gewichte:** Regular `400`, hervorgehobener Text / Feld-Labels /
Fließtext-`<strong>` `600`, Überschriften / aktive Zustände / Status-Badges `700`.

### Body + Hintergrund-Muster

```css
*, *::before, *::after {
	box-sizing: border-box;
	margin: 0;
	padding: 0;
}

body {
	background: var( --bg );
	color: var( --text );
	font-family: 'DM Sans', system-ui, sans-serif;
	min-height: 100vh;
	line-height: 1.5;
	padding: 32px 16px 64px;
	position: relative; /* required for the ::before layer */
}

/* Background grid pattern */

body::before {
	content: '';
	position: fixed;
	inset: 0;
	z-index: -1;
	background-image:
		linear-gradient( to right, rgba( 255, 255, 255, 0.04 ) 1px, transparent 1px ),
		linear-gradient( to bottom, rgba( 255, 255, 255, 0.04 ) 1px, transparent 1px );
	background-size: 24px 24px;
	mask-image: radial-gradient( ellipse at center, transparent, var( --bg ) );
	-webkit-mask-image: radial-gradient( ellipse at center, transparent, var( --bg ) );
}
```

### Komponenten (Basis)

```css
.wrap {
	max-width: 860px;
	margin: 0 auto;
}

/* Surface card */

.card {
	background: var( --surface );
	border: 1px solid var( --border );
	border-radius: var( --radius );
	padding: 18px 20px;
	margin-bottom: 16px;
}

/* Primary button */

button {
	background: var( --accent );
	color: #1a1d23;
	border: none;
	border-radius: 6px;
	font-family: inherit;
	font-size: 0.85rem;
	font-weight: 600;
	padding: 9px 18px;
	cursor: pointer;
	transition: opacity 0.15s;
}

button:hover { opacity: 0.85; }

button.secondary {
	background: var( --surface-2 );
	color: var( --text-dim );
	border: 1px solid var( --border );
}

button.secondary:hover {
	opacity: 1;
	color: var( --text );
	border-color: var( --accent );
}

/* Inputs */

input[type="text"] {
	width: 100%;
	background: var( --surface-2 );
	border: 1px solid var( --border );
	border-radius: 6px;
	color: var( --text );
	font-family: inherit;
	font-size: 0.9rem;
	padding: 9px 12px;
	outline: none;
}

input[type="text"]:focus { border-color: var( --accent ); }

/* Visible focus for keyboard users */

input[type="text"]:focus-visible,
button:focus-visible,
.chip:focus-visible {
	outline: 2px solid var( --accent );
	outline-offset: 2px;
}

/* Toggle chips */

.chips { display: flex; flex-wrap: wrap; gap: 6px; }

.chip {
	background: var( --surface-2 );
	border: 1px solid var( --border );
	color: var( --text-dim );
	font-family: inherit;
	font-size: 0.78rem;
	font-weight: 600;
	padding: 6px 12px;
	border-radius: 999px;
	cursor: pointer;
	transition: background 0.15s, color 0.15s, border-color 0.15s;
}

.chip:hover { opacity: 1; color: var( --text ); border-color: var( --accent ); }

.chip[aria-pressed="true"] {
	background: var( --accent );
	color: #1a1d23;
	border-color: var( --accent );
}

/* Inline status badge (ok / warn / err) */

.len {
	display: inline-block;
	font-family: 'DM Sans', sans-serif;
	font-size: 0.68rem;
	font-weight: 700;
	padding: 1px 7px;
	border-radius: 999px;
	margin-left: 6px;
	vertical-align: middle;
}

.len.ok { background: rgba( 106, 191, 105, 0.16 ); color: var( --green ); }
.len.warn { background: var( --accent-dim ); color: var( --accent ); }
.len.err { background: rgba( 224, 108, 108, 0.15 ); color: var( --red ); }
```

---

## 2. Beschreibungs-Accordion (Pflicht)

Jede App bekommt unten eine Beschreibung in aufklappbaren Accordions – erklärt,
was die App tut und was die wichtigen Felder/Optionen bedeuten. Bei mehreren
Themen aufteilen und mit einer Überschrift (`legend-head`) gruppieren.

### CSS

```css
/* Intro heading above stacked accordions */

.legend-head {
	margin-top: 28px;
	margin-bottom: 6px;
	font-size: 0.72rem;
	text-transform: uppercase;
	letter-spacing: 0.04em;
	color: var( --text-dim );
	font-weight: 700;
}

.legend-head + .faq { margin-top: 0; }
.faq + .faq { margin-top: 8px; }

/* Accordion */

.faq {
	background: var( --surface );
	border: 1px solid var( --border );
	border-radius: var( --radius );
	padding: 0 20px;
	margin-top: 24px;
}

.faq > summary {
	display: flex;
	align-items: center;
	gap: 10px;
	padding: 16px 0;
	font-size: 0.9rem;
	font-weight: 700;
	color: var( --text );
	cursor: pointer;
	list-style: none;
}

.faq > summary::-webkit-details-marker { display: none; }

.faq > summary::before {
	content: "";
	width: 7px;
	height: 7px;
	border-right: 2px solid var( --accent );
	border-bottom: 2px solid var( --accent );
	transform: rotate( -45deg );
	transition: transform 0.2s;
	flex-shrink: 0;
}

.faq[open] > summary::before { transform: rotate( 45deg ); }

.faq__body {
	padding-bottom: 20px;
	font-size: 0.85rem;
	color: var( --text-dim );
}

.faq__body p { margin-bottom: 10px; }
.faq__body p:last-child { margin-bottom: 0; }
.faq__body strong { color: var( --text ); }
.faq__body code {
	font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
	font-size: 0.82em;
	color: var( --accent );
}

/* Definition list inside an accordion (field reference) */

.faq dl {
	display: grid;
	grid-template-columns: 160px 1fr;
	gap: 12px 16px;
	margin: 0;
}

.faq dt {
	font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
	font-size: 0.82rem;
	font-weight: 600;
	color: var( --accent );
	word-break: break-word;
}

.faq dd { margin: 0; font-size: 0.85rem; color: var( --text-dim ); }
.faq dd strong { color: var( --text ); font-weight: 600; }

/* Recommended-value highlight */

.rec { color: var( --green ); font-weight: 600; white-space: nowrap; }

@media ( max-width: 520px ) {
	.faq dl { grid-template-columns: 1fr; gap: 3px 0; }
	.faq dd { margin-bottom: 10px; }
	.faq dd:last-child { margin-bottom: 0; }
}
```

### Markup

```html
<p class="legend-head">Erklärungen</p>

<details class="faq">

	<summary>Was macht das Tool?</summary>

	<div class="faq__body">

		<p>Kurzer Fließtext: Zweck der App, Eingabe → Ausgabe, eine Grenze/der wichtigste Hinweis.</p>

	</div>

</details>

<details class="faq">

	<summary>Felder &amp; Optionen</summary>

	<div class="faq__body">

		<dl>

			<dt>Feldname</dt>
			<dd>Was es tut. <span class="rec">Richtwert</span>, wenn es einen gibt.</dd>

		</dl>

	</div>

</details>
```

**Inhaltsregeln:** erst *was macht das Tool*, dann *was bedeutet jedes Feld*.
Richtwerte/Empfehlungen mit `<span class="rec">`. HTML-Entities escapen
(`&amp;`, `&lt;`, `&gt;`, `&ndash;`). Ton: knapp, technisch, kein Marketing.

---

## 3. Seiten-Skelett (Vorlage)

```html
<!DOCTYPE html>
<html lang="de">
<head>

	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta name="robots" content="noindex, nofollow">
	<title>App-Name</title>

	<style>
		/* @import fonts, :root tokens, body + body::before, components … */
	</style>

</head>
<body>

	<a href="#main-content" class="skip-link" aria-label="Zum Hauptinhalt springen">Zum Hauptinhalt springen</a>

	<div class="wrap">

		<h1>App-Name</h1>
		<p class="subtitle">Ein-Satz-Beschreibung &middot; ohne Backend</p>

		<main id="main-content">

			<div class="card">
				<!-- form / controls -->
			</div><!-- end /.card -->

			<div id="results"></div>

		</main><!-- end /#main-content -->

		<p class="legend-head">Erklärungen</p>
		<!-- <details class="faq"> … accordions … -->

	</div><!-- end /.wrap -->

	<script>
		( function() {
			"use strict";
			// vanilla JS
		})();
	</script>

</body>
</html>
```

---

## 4. Code-Style (LS-Standard)

- **Tabs** für Einrückung (keine Spaces).
- **Leerzeichen innerhalb von Klammern** bei Strings/Argumenten: `querySelector( '.x' )`, `var( --accent )`.
- **Leerzeichen nach `!`:** `if ( ! el ) return;`
- **Callbacks schließen mit `});`** – kein Space vor `}`.
- **Vanilla JS first** – ES6+ (`const`/`let`, Arrow Functions, `forEach`, Template Literals, `classList`).
- **Kommentare auf Englisch**, nur wichtige Zeilen kommentieren.
- **Alles in einer `index.html`** (inline `<style>` + `<script>`), IIFE + `"use strict"`.
- **Barrierefreiheit:** Skip-Link, `aria-*`, sichtbarer Fokus (`:focus-visible`), `role="status"` für Live-Ausgaben.
- **Deployment:** GitHub Pages, `main` / root. `.gitignore`: `.DS_Store`, `.claude`.

---

## 5. App-Status (Stand 2026-11-29)

Was pro App noch offen ist (`✓` = vorhanden, `–` = fehlt / nachrüsten):

| App | LS-CI Tokens | Hintergrund-Muster | Accordion |
|---|:---:|:---:|:---:|
| seo-tool | ✓ | ✓ | ✓ |
| dns-lookup | ✓ | ✓ | ✓ |
| placeholder-generator | ✓ | ✓ | – |
| color-tools | ✓ | ✓ | – |
| text-tools | ✓ | ✓ | – |
| bikepacking-checklist | ✓ | – | – |
| clamp-generator | ✓ | – | – |
| clean-filenames | ✓ | – | – |
| device-lab | ✓ | – | – |
| favicon-generator | ✓ | – | – |
| fontsize-generator | ✓ | – | – |
| password-generator | ✓ | ✓ | ✓ |
| squash | ✓ | – | – |
| webp-converter | ✓ | – | – |
| website-checklist | ✓ | – | – |
| wp-migration-query-tool | ✓ | – | – |
| dayz-basebuilding | eigenes Styling | – | – |
| dayz-crafting | eigenes Styling | – | – |
| dayz-food | eigenes Styling | – | – |

**Kurzfassung:** Fast alle Apps haben die Tokens, aber nur 5 das Muster und nur 2
die Accordions. Offen für die meisten: **Hintergrund-Muster + Accordion**.
Die `dayz-*`-Tools bleiben außen vor (eigenes Game-Styling).
