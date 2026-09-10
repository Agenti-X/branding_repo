# Agentix Brand & Design System Guide

Source of truth operativa per costruire, estendere e modificare il sito Agentix mantenendo un output visivamente indistinguibile dalle pagine attualmente in produzione. Il documento non ridisegna il sito, lo descrive. Se una regola qui contraddice il sito live, vince il sito live e la regola va corretta.

Ultima verifica: 19 agosto 2026.
Sito di riferimento: `https://agentixai-newwebdev-august.vercel.app/` (dominio pubblico `www.agentix.it`).

Nota sui design tokens: i valori numerici di colore, tipografia, spacing, radius e shadow riportati nella sezione "Visual Identity" derivano dal foglio pubblico `/_astro/Layout.<hash>.css`. Il file è content-hashed e cambia ad ogni build. Se si collega il repository sorgente, verificare la corrispondenza tra questi token e le variabili CSS live prima di introdurre nuovi valori. Non introdurre nuovi valori a occhio.

---

## 1. Purpose

Questo file serve a un coding agent (Claude Code, Cursor, sviluppatore umano) per:

1. creare una nuova pagina Agentix da zero,
2. modificare una pagina esistente senza rompere il linguaggio visivo,
3. creare una landing page (soluzione, servizio, verticale, case study, bando),
4. creare un nuovo componente coerente con quelli esistenti,
5. aggiungere sezioni a una pagina esistente,

ottenendo un risultato nativamente allineato al sito attuale, senza reinterpretare il design ogni volta.

Ogni sezione del documento è pensata per informare una decisione operativa. Se non lo fa, va tagliata.

---

## 2. Brand Positioning

### Chi è Agentix

Agentix è una software house AI con sede a Bergamo, brand con cui opera **DigitalX Studio S.r.l.** (P. IVA 04930950169, Passaggio Canonici Lateranensi 12, Bergamo, Italia). Contratti, fatture e rapporti commerciali fanno capo alla società.

### Cosa fa

Progetta e sviluppa software su misura, AI Agents, automazioni e integrazioni che migliorano processi reali di aziende e PMI in Italia.

### Come si posiziona

Prima software house, poi AI. L'AI (agenti, GPT aziendali, automazioni) è la forma tecnica di risoluzione quando è la scelta corretta, non l'identità del brand. Il brand NON deve mai comunicare come:

* agenzia di marketing,
* wrapper di ChatGPT,
* catalogo di chatbot,
* startup AI da gradienti e sparkles,
* fornitore di soli servizi consulenziali senza prodotto.

### Promessa di comunicazione (usare come filtro sul copy e sui visual)

Problema aziendale → processo → sistema → implementazione → risultato misurabile. In quest'ordine.

---

## 3. Design Principles

1. **Il problema aziendale viene prima della tecnologia.** Se una sezione parla di tecnologia senza legarla a un processo o a un risultato, riscriverla.
2. **Verificabilità.** Ogni claim numerico deve poter essere ricondotto a una pagina case study o a un dato pubblico del sito. Non inventare metriche.
3. **Densità editoriale, non densità da dashboard.** Molto spazio negativo, gerarchie tipografiche nette, poche cose per schermata.
4. **Un solo focus per sezione.** Una tesi, una immagine dominante, una CTA principale.
5. **Riuso prima di creazione.** Prima di inventare un componente, cercarne uno equivalente già presente nel repo.
6. **Il design è al servizio della SEO.** Il contenuto testuale importante deve stare nell'HTML iniziale, con gerarchia H1 → H2 → H3 corretta.
7. **Nessun elemento decorativo gratuito.** Ogni linea, ogni icona, ogni step numerato deve indicare dipendenza, avanzamento o funzione.

---

## 4. Source of Truth Hierarchy

Quando un coding agent deve scegliere un valore o un pattern, consulta le fonti in quest'ordine e si ferma alla prima che ha una risposta:

1. **Implementazione in produzione** (sito live e componenti già usati su pagine simili).
2. **Componenti condivisi del repository Agentix** (layout, ui, section wrappers).
3. **Design tokens globali** (CSS custom properties, Tailwind config se presente).
4. **Questo documento.**
5. **Interpretazione creativa page-specific**, solo come ultima risorsa e senza introdurre nuovi tokens.

Un valore inventato che contraddice i primi 3 livelli è un bug.

---

## 5. Visual Identity

### 5.1 Logo

Simbolo ufficiale: `images/agentix-logo-icon.png` (PNG trasparente, 1000×1000 px).
Wordmark: parola "Agentix" in Geist Medium 500 accanto al simbolo.

Composizione consigliata:

* Simbolo a sinistra, wordmark a destra.
* Altezza del wordmark: 42 → 48% dell'altezza del simbolo.
* Distanza simbolo/wordmark: circa 0,45× l'altezza del simbolo.
* Area di rispetto: almeno 0,5× l'altezza del simbolo su ogni lato.

Uso:

* Versione scura su fondi chiari (Canvas, Panel, bianco).
* Versione bianca su fondi scuri, senza ombre né contorni.
* Non deformare, ruotare, ricolorare in blu accent pieno, ricostruire.

### 5.2 Color System

Palette globale (token CSS come da bundle `Layout.*.css` documentato). Non introdurre altri hex senza approvazione.

**Neutri e superfici**

| Ruolo semantico | Token | Valore |
|---|---|---|
| Canvas / background pagina | `--canvas` | `#F6F6F6` |
| Canvas soft / raised | `--canvas-soft` | `#F1F1EE` |
| Panel / surface | `--panel` | `#FFFFFF` |
| Inverse / dark surface | `--inverse` | `#0F0F0F` |
| Inverse soft (superfici rialzate scure) | `--inverse-soft` | `#1E1E1E` |
| Ink / testo primario | `--ink` | `#171717` |
| Ink soft | `--ink-soft` | `#262626` |
| Body / testo descrittivo | `--body` | `#5F5F5F` |
| Muted / label, note, metadati | `--muted` | `#8A8A8A` |
| Testo su inverse (body) | `--on-inverse-muted` | `#FFFFFFAD` |

**Accent**

| Ruolo | Token | Valore |
|---|---|---|
| Accent principale | `--accent` | `#51A2FF` |
| Accent hover / strong | `--accent-strong` | `#3590F5` |
| Accent soft | `--accent-soft` | `#4FA0FF` |
| Blue glow radiale | `--accent-glow` | `#51A2FF1A` verso trasparente |

**Bordi e linee**

| Ruolo | Token | Valore |
|---|---|---|
| Line standard su chiaro | `--line` | `#11111124` |
| Line soft | `--line-soft` | `#11111114` |
| Line strong | `--line-strong` | `#1111113D` |
| Line inverse | `--line-inverse` | `#FFFFFF1A` |
| Line inverse strong | `--line-inverse-strong` | `#FFFFFF3D` |

**Stati funzionali**

| Ruolo | Valore |
|---|---|
| Success | `#17864B` |
| Warning | `#A66B14` |
| Danger | `#BD3E38` |
| Info | `#2563EB` |

**Regole di proporzione (obbligatorie)**

* 70 → 80% superfici neutre (`#F6F6F6`, `#FFFFFF`, `#0F0F0F`).
* 15 → 25% testo e strutture (ink, body, linee).
* 5 → 10% accent blu `#51A2FF`, usato come highlight, non come colore dominante.
* Nessun gradiente multicolore. L'unico effetto luminoso ammesso è un radial glow blu molto leggero.

**Colori proibiti**: viola, verde neon, gradienti "AI" tipo rainbow, palette pastello, arancioni SaaS. Nessun colore fuori palette in nessuna pagina.

### 5.3 Typography

Due famiglie, entrambe da Google Fonts.

* **Geist** (primaria). Pesi ammessi: 400 Regular, 500 Medium, 600 Semibold. Usata per display, titoli, paragrafi, dati, wordmark.
* **JetBrains Mono** (secondaria). Pesi ammessi: 400 Regular, 500 Medium. Usata per eyebrow, label, navigazione, numerazione, metadati, microcopy tecnica.

Nessun altro font è ammesso. Vietati Arial, Aptos, Andale Mono, Inter, Poppins, Manrope.

**Scala tipografica** (valori CSS clamp() presenti nel bundle Layout):

| Ruolo | font-size | line-height | letter-spacing | Font/weight |
|---|---|---|---|---|
| Hero display | `clamp(2.875rem, 5.5vw, 4rem)` | 0.98 | −0.025em | Geist 400 |
| Display XL | `clamp(2.375rem, 4.7vw, 4rem)` | 1.02 | −0.035em | Geist 400 |
| Display LG (H1 pagine interne) | `clamp(1.875rem, 3.5vw, 3rem)` | 1.06 | −0.025em | Geist 400/500 |
| Heading LG (H2) | `clamp(1.5rem, 2.3vw, 2rem)` | 1.15 | −0.018em | Geist 500 |
| Heading MD (H3) | `1.25rem` | 1.25 | −0.01em | Geist 500 |
| Body LG (paragrafo intro) | `1.125rem` | 1.55 | 0 | Geist 400 |
| Body MD (paragrafo standard) | `1rem` | 1.55 | 0 | Geist 400 |
| Body SM (metadati, footer) | `0.875rem` | 1.45 | 0 | Geist 400 |
| Mono label / eyebrow | `0.6875rem` | 1.3 | 0.08em | JetBrains Mono 500, UPPERCASE |
| Button | `0.8125rem` | 1 | 0.035em | JetBrains Mono 400/500 |

**Regole d'uso obbligatorie**

* Un solo H1 per pagina. Corrisponde al titolo principale dell'hero.
* H2 introducono ogni sezione. H3 solo dentro sezioni corpose.
* Titoli MAI in tutto maiuscolo. L'unico uppercase è la label mono.
* Tracking negativo sui display. Tracking neutro sui body. Tracking positivo (0.08em) solo su label mono.
* Max-width paragrafo: circa 620 → 760 px (container narrow/text). Non lasciare paragrafi larghi 1240 px.
* Non usare Geist in weight 700 o superiori. Non usare italic salvo eccezioni motivate.

### 5.4 Spacing

Base 4 px. Scala effettiva usata dal sito:

`4 / 8 / 12 / 16 / 24 / 32 / 64 / 88 / 96 / 128`

Token:

| Token | Valore |
|---|---|
| `--space-1` | 4 px |
| `--space-2` | 8 px |
| `--space-3` | 12 px |
| `--space-4` | 16 px |
| `--space-6` | 24 px |
| `--space-8` | 32 px |
| `--space-12` | 64 px |
| `--space-16` | 88 px |
| `--space-24` | 96 px |
| `--space-32` | 128 px |

**Container widths**

| Container | Max width |
|---|---|
| Page container | 1240 px |
| Text container | 760 px |
| Narrow container | 620 px |

**Ritmo verticale delle sezioni (obbligatorio)**

| Contesto | Padding verticale desktop | Padding verticale mobile |
|---|---|---|
| Sezione standard | 96 → 128 px | 64 → 88 px |
| Sezione compatta | 64 px | 48 px |
| Hero pagina interna | 96 → 128 px | 64 → 88 px |
| Hero home | video full-viewport, gestito separatamente |

**Ritmo intra-sezione (verticale, ordine standard)**

* Eyebrow → H2: 12 → 16 px.
* H2 → paragrafo descrittivo: 16 → 24 px.
* Paragrafo → CTA/componente: 24 → 32 px.
* Card gap / grid gap: 24 → 32 px.
* Padding orizzontale mobile del container: 24 → 32 px.

### 5.5 Layout & Grid

**Griglie ricorrenti**

* Griglia 4 colonne bordate (offerta homepage, catalogo soluzioni hub). Colonne separate da linee `--line` 1 px, senza card arrotondate.
* Griglia 3 colonne (integrazioni per categoria, sotto-blocchi "cosa include").
* Griglia 2 colonne asimmetrica (split MPMI/Grandi Imprese, "Cloud vs On-Premise").
* Layout editoriale a colonna singola (paragrafi, FAQ, sezioni "cosa cambia per l'azienda").

**Spazio negativo**

Le sezioni Agentix respirano. Non riempire lo spazio con card o icone accessorie. Se una sezione risulta vuota, ridurre il padding o dedicare la sezione a una sola idea, non aggiungere elementi.

### 5.6 Borders & Radius

Il sito è geometrico. I bordi sono più presenti delle ombre.

| Token | Valore | Uso |
|---|---|---|
| `--radius-xs` | 3 px | badge, chip |
| `--radius-sm` | 6 px | input, dropdown |
| `--radius-md` | 8 → 10 px | default (bottoni, card, pannelli) |
| `--radius-xl` | 14 px | header flottante, contenitori grandi |
| `--radius-pill` | 9999 px | SOLO indicatori di stato, mai bottoni |

**Regole**

* Nessuna card SaaS con radius 24 → 32 px.
* Bordi 1 px `--line` su chiaro, `--line-inverse` su scuro.
* Bordi sottili strutturano la composizione. Se un elemento non ha una funzione strutturale, non aggiungere bordo.
* Non usare bordi luminosi/glow decorativi.

### 5.7 Shadows & Effects

Ombre pressoché assenti. Quando servono:

* Elevata (hero card, mockup rialzato): `0 24px 60px -22px #0000001F, 0 6px 18px -10px #0000000F`.
* Nessuna ombra sui bottoni salvo hover soft (opzionale).
* Nessuna ombra colorata (mai blu, mai viola).

**Effetti proibiti**: glassmorphism, backdrop-filter blur decorativo, glow multipli, sparkles, noise pesante, gradient background lucidi.

**Unico effetto atmosferico ammesso**: alone radiale blu leggerissimo `#51A2FF1A → transparent`, usato dietro un claim su fondo scuro, mai come background di sezione chiara.

### 5.8 Background System

Regola generale: quasi tutto il sito è **light**. L'unica pagina in dark dominante è la home (video hero). Le pagine interne (soluzioni, servizi, portfolio, corporate, pricing, bandi, blog, partner, contatti) sono su fondo chiaro `#F6F6F6` o `#FFFFFF`. Non introdurre pagine intere in dark mode.

Backgrounds ammessi:

| Contesto | Background |
|---|---|
| Hero home | video loop `/videos/agentix-hero-loop.mp4` in full viewport, nessun overlay pesante |
| Sezione chiara standard | `#F6F6F6` |
| Sezione alternata | `#F1F1EE` (canvas soft) o `#FFFFFF` |
| Pannello / card | `#FFFFFF` |
| Sezione dark occasionale (CTA finale enfatica) | `#0F0F0F` con testo `#FFFFFF` + `#FFFFFFAD` |
| Superfici rialzate su dark | `#1E1E1E` |

Vietati: gradienti sezione multicolore, immagini decorative di sfondo (astronavi, cervelli, robot), pattern geometrici a caso. Il pattern puntinato sottile è ammesso solo dietro una console/blueprint tecnico, non come wallpaper.

---

## 6. Navigation

### 6.1 Header

Elemento globale presente su tutte le pagine.

**Struttura (sinistra → destra)**

1. Logo Agentix (simbolo + wordmark).
2. Menu principale (link e dropdown, vedi 6.2).
3. Nessun CTA button dedicato nell'header. I CTA vivono nell'hero e in fondo pagina.

Skip link a11y: "Vai al contenuto principale".

### 6.2 Voci del menu principale

Struttura reale in produzione:

1. **Soluzioni** (mega menu, 3 colonne)
   * *Percorsi per impresa*: Soluzioni per MPMI, Soluzioni per grandi imprese
   * *AI e automazione*: Agenti AI, Automazioni AI, GPT Aziendale, Integrazione AI, CRM AI
   * *Verticali e custom*: Sviluppo Custom AI & MVP, Quote AI, AI Legale, AI Book Scraping & Analysing, SEO AI
2. **Servizi** (dropdown colonna singola): Sviluppo Software AI, Consulenza AI, Assessment AI, Formazione AI, AI4Excellence, AI Act & GDPR Compliance
3. **Utility** (dropdown colonna singola): Portfolio, Blog, Risorse, Prezzi, Chi siamo, Lavora con noi, Scarica la brochure
4. **Bandi e Agevolazioni** (link diretto)
5. **Diventa Partner** (link diretto)
6. **Contatti** (link diretto)

Tipografia menu: JetBrains Mono 500, tracking 0.08em, dimensione mono label.
Comportamento mega menu: apertura hover/click, background `#FFFFFF` con bordo `--line` 1 px, radius `--radius-xl`.

### 6.3 Footer

Elemento globale, sfondo chiaro (canvas), 4 colonne:

* **Col 1 · Soluzioni**: Soluzioni per MPMI, Soluzioni per grandi imprese, Agenti AI, Automazioni AI, GPT Aziendale, Integrazione AI, CRM AI, Sviluppo Custom AI & MVP, Quote AI, AI Legale, AI Book Scraping & Analysing, SEO AI.
* **Col 2 · Servizi**: Sviluppo Software AI, Consulenza AI, Assessment AI, Formazione AI, AI4Excellence, AI Act & GDPR Compliance.
* **Col 3 · Azienda**: Prezzi, Bandi e Agevolazioni, Portfolio, Blog, Chi siamo, Diventa partner, Lavora con noi, Contatti, Brochure.
* **Col 4 · Contatti**: "Agentix, Software House AI" · Bergamo, Milano, Italia · `info@agentixai.it` · Business development: `l.pezzotta@agentixai.it` · Tel: +39 347 868 4723.

Copyright: "© 2026 Agentix, Brand di DigitalX Studio S.r.l. Tutti i diritti riservati."
Nessuna icona social. Non aggiungerne senza indicazione esplicita.

---

## 7. Buttons & Links

Sistema minimale, rettangolare, mai pill per i bottoni.

**Varianti presenti in produzione**

| Variante | Uso | Background | Testo | Bordo | Radius |
|---|---|---|---|---|---|
| Primary dark | CTA principale su fondo chiaro | `#0F0F0F` | `#FFFFFF` | none | `--radius-md` |
| Primary light | CTA principale su fondo scuro | `#FFFFFF` | `#171717` | none | `--radius-md` |
| Primary accent | Enfasi selettiva, un solo elemento focale | `#51A2FF` | `#0F0F0F` o `#FFFFFF` (test contrasto) | none | `--radius-md` |
| Secondary outline (chiaro) | CTA secondaria | transparent | `#171717` | 1 px `--line-strong` | `--radius-md` |
| Secondary outline (dark) | CTA secondaria su fondo scuro | transparent | `#FFFFFF` | 1 px `--line-inverse-strong` | `--radius-md` |
| Arrow link | Link contestuale dentro card e paragrafi | inline | `#171717` o `#51A2FF` | none | none |

**Dimensioni**

* Altezza standard: 44 → 48 px.
* Padding orizzontale: 20 → 28 px.
* Tipografia: JetBrains Mono, 0.8125 rem, tracking 0.035em, weight 400/500.
* Icona freccia `→` opzionale, size proporzionata al testo, mai animata in modo appariscente.

**Hover / focus**

* Hover: shift di background (dark → `#262626`, light → `#F1F1EE`) o passaggio a `--accent-strong` per accent, sempre con transition 150 → 200 ms ease-out.
* Focus visible: outline 2 px `#51A2FF` con offset 2 px. Mai rimuovere l'outline.

**Regole**

* Max 2 CTA per hero. La primaria dark è quella dominante, la secondaria è outline.
* CTA di acquisto diretto ("Acquista X") esistono SOLO sulla pagina SEO AI ed è un pattern eccezionale, non replicare altrove senza brief esplicito.
* Non creare bottoni con radius pill, gradient background, shadow decorativa, glow.

---

## 8. Iconography

Sistema stroke-based, coerente, tecnico.

* Canvas SVG: 20 × 20.
* `fill="none"`.
* Stroke: `currentColor`.
* Stroke width: 1.6 px.
* Line cap: round. Line join: round.

Set base incluso (`icons/*.svg`): software, ai-agent, integration, team-process, security, knowledge, growth, document, send, chat.

**Regole**

* Dimensione digitale: 18 → 24 px inline, 24 → 36 px in mockup/console.
* Colore predefinito `#171717` su chiaro, bianco su scuro. Accent `#51A2FF` solo su un elemento focale.
* Nessuna icona filled, nessuna emoji come icona, nessuna icona 3D, nessuna illustrazione cartoon, nessun cervello luminoso, nessun robot, nessun circuito decorativo.
* Se un contenitore circolare non ha funzione (badge di stato, indicatore attivo), non usarlo.
* Non mescolare librerie con stroke width diversi.

---

## 9. Software / Product Visual Language

Questa è la sezione più caratterizzante di Agentix. Il sito comunica prodotti AI attraverso rappresentazioni tecniche credibili, non illustrazioni astratte.

**Componenti visuali ricorrenti** (usati sulle pagine soluzioni e alcuni servizi):

* **Live console / execution log**. Rettangolare, bordi sottili, microcopy JetBrains Mono. Struttura: request → passaggi numerati 01 → 04 → risultato → log con stato "In esecuzione" o simile. Esempio: `/soluzioni/ai-agents/`, `/soluzioni/automazioni-ai/`.
* **Timeline / process 01 → 04**. Sequenza numerata orizzontale o verticale, con badge numero mono, titolo Geist 500, descrizione breve, freccia `→` come indicatore di avanzamento. Esempio: metodo homepage, tutti gli hero "Come funziona".
* **Integration network**. Nodo centrale (Agentix / il software) collegato a sistemi esterni (SAP, Zucchetti, TeamSystem, Salesforce, HubSpot, Dynamics, ecc.) con linee sottili e etichette mono. Esempio: `/soluzioni/integrazione-ai/`.
* **Product blueprint**. Schema tecnico di un prodotto/agente: input, componenti, output. Bordi 1 px, layout griglia, nessuna decorazione. Esempio: Document Agent in `/soluzioni/ai-agents/`.
* **Knowledge map**. Rappresentazione della RAG: sorgenti documentali → indicizzazione → risposta con citazione. Esempio: `/soluzioni/gpt-aziendale/`.
* **Governance flow**. Diagramma a nodi che mostra il perimetro dell'AI (Utente → Policy → Agente → Strumenti → Approvazione → Esecuzione → Audit). Esempio unico: `/soluzioni/ai-agents/`.
* **Comparison schema**. Es. Cloud vs On-Premise, colonne affiancate con caratteristiche. Esempio: GPT Aziendale.

**Regole**

* Ogni visual di prodotto deve mostrare un percorso input → elaborazione → sistemi → output verificabile.
* Log e stati devono comunicare controllo (accessi, conferme, supervisione umana, audit).
* Una sola console o un solo flusso dominante per sezione. Mai dashboard piena di widget.
* Non usare screenshot stock o mockup 3D. Usare rappresentazioni schematiche 2D coerenti con lo stile del sito.

---

## 10. Components

### 10.1 Label / Eyebrow

Tipografia JetBrains Mono 500, UPPERCASE, tracking 0.08em, colore `--muted` o `--accent`. Facoltativo micro-indicatore quadrato blu 6 × 6 px prima del testo. Usata sopra ogni H2 di sezione principale, sopra l'H1 dell'hero.

### 10.2 Section Heading Block

Pattern ricorrente sopra ogni sezione principale:

```
[Eyebrow mono]
[H2 Geist 500, tracking negativo, corta]
[Paragrafo intro Body LG, max 620 px]
```

Gap tra i tre elementi come da sezione 5.4 (Ritmo intra-sezione).

### 10.3 Card System (razionalizzato)

Il sito NON è un mosaico di card. Le card che esistono realmente sono poche e ripetute.

| Tipologia | Quando | Struttura | Bordo | Radius | Background |
|---|---|---|---|---|---|
| **Offer/Solution card** | Grid 4 colonne (offerta home, catalogo hub MPMI/Enterprise) | Numero mono in alto, H3 al centro, descrizione breve, link "Scopri →" | `--line` 1 px | `--radius-md` | `#FFFFFF` |
| **Case study card (index)** | `/portfolio/` | Tag categoria, titolo, 1 → 2 metriche % | `--line` 1 px | `--radius-md` | `#FFFFFF` |
| **Case study card (inline)** | Sezione "Come le aziende usano Agentix" in home | Settore, titolo, metrica secca | `--line` 1 px | `--radius-md` | `#FFFFFF` |
| **Feature/Use case card** | Sezione "Dove si usa", "Cosa include" | Icona (opzionale), H3, descrizione | `--line` 1 px | `--radius-md` | `#FFFFFF` |
| **Pricing tier card** | Solo GPT Aziendale, CRM AI, Assessment, AI4Excellence, Sviluppo Custom, SEO AI | Nome tier mono, prezzo grande Geist, elenco cosa include, CTA | `--line` 1 px | `--radius-md` | `#FFFFFF` |
| **Article card** | Solo `/blog/` | Data + autore mono, H3, excerpt | `--line` 1 px | `--radius-md` | `#FFFFFF` |
| **Bando card** | Solo `/bandi-agevolazioni/` | Stato (Aperto/In aggiornamento), titolo, ente, importo, scadenza, ambito, eleggibilità | `--line` 1 px | `--radius-md` | `#FFFFFF` |

**Non creare card**:

* con radius > 14 px,
* con ombra colorata,
* con background gradient,
* con icona-cerchio ripetuta 4 volte in griglia (pattern SaaS generico),
* se il contenuto sta meglio in una lista o in un paragrafo.

### 10.4 Marquee / Client Strip

Fascia orizzontale di loghi o nomi in scroll continuo. Usata per clienti (home) e integrazioni. Regole:

* Nessuna bolla, nessun pill, nessun contenitore attorno ai loghi.
* Loghi in scala di grigio o testo mono.
* Loop discreto, velocità lenta, pausa in hover facoltativa.

### 10.5 FAQ

* H2 "Domande su [tema]".
* Elenco accordion, 3 → 7 voci.
* Domanda: Geist 500, Body LG.
* Risposta: Geist 400, Body MD, colore `--body`.
* Border top 1 px `--line` tra le voci. Nessun radius sui pannelli aperti.

Bug editoriale noto (NON replicare come regola): `/servizi/assessment-ai/` ha due H2 FAQ consecutivi ("Domande frequenti" + "Domande sull'Assessment AI"). Un H2 solo per sezione FAQ.

### 10.6 Final CTA Section

Ultima sezione di ogni pagina commerciale/corporate. Ricorrente:

* Sfondo chiaro (canvas o white) oppure sfondo `#0F0F0F` per enfasi.
* H2 in forma di invito diretto ("Verifichiamo cosa serve al tuo CRM", "Parliamo del tuo progetto", "Iniziamo dalla tua situazione attuale").
* Sottotitolo breve.
* 1 o 2 CTA (Primary + Secondary outline).

Formulari CTA ricorrenti confermati (usare quelli, non inventarne di nuovi):

* "Parliamo del tuo progetto" (About, Contatti).
* "Parliamo della collaborazione" (Partner).
* "Il tuo progetto potrebbe essere il prossimo" (Portfolio index, ogni case study detail).
* "Non sai quale agevolazione utilizzare?" (Bandi).
* "Verifichiamo cosa è possibile integrare" (Integrazione AI).
* "Individuiamo cosa automatizzare" (Automazioni AI).
* "Iniziamo dalla tua situazione attuale" (Consulenza).

### 10.7 Separatori

Linee 1 px `--line` su chiaro, `--line-inverse` su scuro. Usate per dividere sezioni della stessa area cromatica o griglie bordate. Nessun decoro (nessuna icona sulla linea, nessun tratteggio, nessuna curva).

### 10.8 Badge di stato / Chip

Ammessi con radius pill SOLO per stati (es. "Aperto" nei bandi, "In esecuzione" nelle console). Dimensioni compatte, mono, contrasto forte.

---

## 11. Section Patterns

Pattern verificati sulle pagine live. Usare questi, non inventarne di nuovi.

* **Hero pagina interna**: Eyebrow ("Soluzioni" / "Servizi" / nome sezione) + H1 (nome soluzione o claim breve) + descrizione 1 → 2 righe + 1 o 2 CTA. Alignment: prevalentemente left, occasionalmente centered (Assessment AI, Consulenza AI). Background chiaro.
* **Live console / demo**: come da sezione 9.
* **In cosa consiste**: H2 espositivo, paragrafo di corpo, eventuale visual tecnico. Nessuna card.
* **Come funziona / Come lavoriamo**: timeline 3 → 4 step numerati.
* **Integrazioni**: H2 tipo "Si collega a…" + logo grid o marquee dei sistemi (Zucchetti, TeamSystem, SAP, Salesforce, HubSpot, Dynamics, Excel, Google Workspace, Microsoft 365, SharePoint, Slack, Teams, Shopify, WooCommerce, database interni).
* **Caso reale inline**: descrizione narrativa + metrica secca (`-70%`, `+40%`, etc.), collegata a un case study detail.
* **Casi d'uso / Dove si usa**: elenco o griglia 3 colonne di scenari.
* **Pricing**: 3 tier orizzontali. Presente solo sulle pagine indicate (10.3).
* **FAQ**: come da 10.5.
* **Related solutions/services**: catalogo di card cross-link.
* **Final CTA**: come da 10.6.
* **Split MPMI / Enterprise**: 2 colonne, chiara vs inverse, sulla home.
* **Metodo 4 fasi**: sezione dedicata con step 01 → 04. Usata sulla home come blocco firma del brand.

---

## 12. Page Archetypes

Ogni archetipo definisce ordine sezioni, background, CTA, componenti. NON uniformare la home alle pagine interne: la home ha ruolo istituzionale.

### 12.1 Homepage

* Background: video hero + sezioni chiare, con split MPMI/Enterprise a contrasto.
* Ordine sezioni verificato:
  1. Header
  2. Hero (video loop, H1 "Software su misura e AI per migliorare i processi aziendali", 2 CTA: "Scopri cosa costruiamo" ancora a `#home-offer-heading`, "Contattaci")
  3. Client logos marquee (eyebrow "Alcuni nostri clienti")
  4. Offerta 4 card (H2 "Costruiamo il prodotto giusto per il processo da migliorare")
  5. Metodo Agentix (H2 "Come sviluppiamo software AI su misura per la tua azienda", 4 step 01 → 04)
  6. Case studies carousel (H2 "Come le aziende usano Agentix", 2 card + CTA "Vedi tutti i case study")
  7. Split MPMI vs Grandi Imprese (H2 "La soluzione cambia con la struttura dell'azienda")
  8. Integrazioni marquee (H2 "Il nuovo software lavora con quello che hai già")
  9. FAQ (H2 "Domande su software AI e AI Agents", 4 Q&A)
  10. Final CTA (H2 "Partiamo dal processo", 2 CTA "Contattaci" + "Richiedi una consulenza")
  11. Footer
* Nessun rail 01 → 08 laterale (il "rail" era una regola del vecchio brand guide, non esiste sul sito).
* Convenzione ID sezione: `home-<sezione>-heading` (es. `#home-offer-heading`) usata dai jump link.

### 12.2 Solution Page

Struttura canonica, ricostruita su `/soluzioni/ai-agents/`, `/automazioni-ai/`, `/gpt-aziendale/`, `/crm-ai/`, `/sviluppo-custom-ai/`, `/integrazione-ai/`, `/ai-legale/`, `/ai-book-scraping/`, `/quote-ai/`.

1. **Hero** (Eyebrow "Soluzioni", H1 nome soluzione, descrizione problem/solution, 1 → 2 CTA "Contattaci" + "Richiedi una consulenza"/"Contatta l'esperto"). Alignment prevalentemente left.
2. **Live console / demo visuale** (opzionale ma canonica sulle soluzioni forti). Titolo del tipo "Guarda un AI Agent al lavoro" / "Guarda il processo muoversi da solo".
3. **"Cosa fa davvero / In cosa consiste"** (H2 espositivo).
4. **"Come funziona / Come sviluppiamo"** (3 → 4 step numerati).
5. **"Si collega ai gestionali che usi già"** (integrazioni + logo grid).
6. **Caso reale inline** con metrica secca, link al case study detail.
7. **"Dove si usa"** (casi d'uso, opzionale).
8. **Pricing** (solo per GPT Aziendale, CRM AI, Sviluppo Custom, SEO AI).
9. **FAQ**.
10. **Related solutions** (opzionale, presente sulle hub).
11. **Final CTA**.

CTA: doppio bottone in hero (Primary dark + Secondary outline), CTA finale con invito verticale ("Verifichiamo cosa serve al tuo CRM").
Background: chiaro. Nessuna solution page è dark.

### 12.3 Solution Hub Page (MPMI / Grandi Imprese)

Variante specifica delle pagine `/soluzioni/mpmi/` e `/soluzioni/grandi-imprese/`. NON usarla per le soluzioni verticali.

1. Hero centered, H1 istituzionale ("L'AI costruita sulla dimensione della tua impresa", "Dall'MVP alla piattaforma AI aziendale"), 2 CTA.
2. "Partiamo dal problema che conta davvero" (posizionamento).
3. "Custom significa utile" / "Validare prima, integrare bene, estendere con controllo".
4. "Come iniziamo" / "Un ingresso strutturato nel progetto AI" (timeline 2 → 3 step).
5. "Catalogo completo" (grid di 10 card che rimandano alle soluzioni verticali).
6. FAQ (2 → 3).
7. Final CTA ("Troviamo il primo progetto ad alto impatto" / "Definiamo il caso d'uso da portare in produzione").

Niente console, niente pricing, niente case study inline.

### 12.4 Service Page

Struttura ricostruita su `/servizi/sviluppo-software-ai/`, `/consulenza-ai/`, `/assessment-ai/`, `/formazione-ai/`, `/ai4excellence/`, `/servizi/ai-act-compliance/`.

Nota URL: la pagina AI Act ha URL `/servizi/ai-act-compliance/`, NON `/servizi/ai-act-gdpr/`. Nota corporate: la pagina About ha URL `/software-house-bergamo/`, NON `/chi-siamo/`.

1. **Hero** (Eyebrow "Servizi", H1 nome servizio, CTA singolo o doppio). Alignment prevalentemente center.
2. **"Cosa succede / cosa ottieni"** (transformation map o product blueprint).
3. **"Fasi del progetto"** (3 → 4 step numerati).
4. **"Cosa include"** / "Deliverable".
5. **Integrazioni** (solo su Sviluppo Software AI, AI Act).
6. **Pricing indicativo** (Assessment, AI4Excellence).
7. **FAQ** (5 → 7 voci, più corposa che sulle soluzioni).
8. **Final CTA** con cross-sell verso altri servizi (Assessment ↔ AI4Excellence ↔ Formazione).

Niente case study inline (rimando a portfolio).

### 12.5 Case Study Detail

Struttura IDENTICA su tutti i case study analizzati (`assistente-interno-ai-documentale`, `automazione-ai-manutenzione-industriale`, `agente-ai-lead-generation-b2b`). Riprodurre questa sequenza esatta:

1. Hero: nome soluzione + tag (es. "Assistente Interno AI · RAG Agent").
2. Sottotitolo settore/cliente anonimizzato (es. "Servizi Professionali: Studio professionale").
3. **H2 "Il problema"** con eyebrow "Da dove siamo partiti".
4. **H2 "La soluzione"** con eyebrow "Cosa abbiamo costruito".
5. **H2 "Come abbiamo lavorato"** con eyebrow "L'approccio" (3 step).
6. **H2 "Il risultato"** con eyebrow "Cosa è cambiato" (metriche %).
7. **H2 "Vuoi approfondire la soluzione usata?"** (link alla soluzione correlata).
8. **H2 "Altri progetti"** con eyebrow "Altri case study" (card correlate).
9. Final CTA "Il tuo progetto potrebbe essere il prossimo".

Regole rigide:
* Clienti anonimizzati per settore, mai nome esplicito, mai logo, mai foto, mai testimonial con volto.
* Metriche in `-XX%` / `+XX%` inline nel testo, non in KPI tile grafici.
* Non aggiungere "Prima / Dopo" visuali.

### 12.6 Case Study Index (`/portfolio/`)

* Hero: eyebrow "Portfolio" + H1 "Case study: AI Agents e automazioni per aziende".
* Sezione unica di card con eyebrow "Problema, soluzione, risultato".
* Nessun filtro per categoria.
* Final CTA "Il tuo progetto potrebbe essere il prossimo".

### 12.7 Corporate / About (`/software-house-bergamo/`)

* Hero H1 "Software House AI a Bergamo".
* H2 SEO lungo di supporto "Software e intelligenza artificiale per aziende a Bergamo e in Italia".
* Sezione "Visione e missione" (2 card in `grid grid-2`, pattern riusato da `/soluzioni/grandi-imprese/`: Visione = orizzonte di lungo periodo, Missione = metodo operativo quotidiano).
* Sezione "Il nostro approccio" (3 sotto-blocchi: "Partiamo dai processi reali", "Supervisione umana sempre disponibile", "Prototipo prima di tutto").
* "Dove siamo".
* "Cosa abbiamo costruito".
* Blocco legale "Agentix è un marchio di DigitalX Studio S.r.l." (P. IVA, sede).
* Final CTA "Parliamo del tuo progetto".

Assenze da rispettare: niente team members, niente bio, niente foto, niente timeline, niente logo cliente, niente numeri corporate (il "12 persone / 100+ clienti" compare SOLO su `/contatti/`). Visione e missione sono ammesse (aggiunte volutamente); una lista di "valori aziendali" generica (tipo "Integrità, Innovazione, Trasparenza") resta da evitare perché non verificabile e generica.

### 12.8 Partner (`/diventa-partner/`)

Hero "Partner program" + claim "La competenza AI che completa la tua relazione commerciale".
Sezioni: Un'offerta più completa → Modelli di collaborazione (3 tipi: Referral / Commercial / Solution) → Cosa puoi proporre → A chi è rivolto → Come funziona → Condizioni trasparenti → Final CTA "Parliamo della collaborazione".
Nessun form dedicato, CTA rimanda a email e telefono BD.

### 12.9 Bandi (`/bandi-agevolazioni/`)

Hero "Bandi e agevolazioni per innovazione, AI e formazione".
Sezioni: "Opportunità disponibili" → "Catalogo bandi e fondi" (card verticali espandibili, tutto inline, senza pagine detail) → Final CTA "Non sai quale agevolazione utilizzare?".
Filtri per tipo bando. Ogni card: stato, titolo, ente, importo, scadenza, ambito, eleggibilità.

### 12.10 Pricing (`/prezzi/`)

Pagina utility con tabelle prezzi (range €, sottotier Base/Standard/Enterprise) e FAQ dedicata. Non riprodurre altrove.
CTA finale "Parliamo del tuo caso specifico".

### 12.11 Blog (`/blog/`)

Hero "Blog" + H2 SEO "Casi di successo e guide su AI e automazione".
Filtri categoria a chip cliccabili (Tutti / AI Agents / Automazioni AI / Marketing AI, ecc.).
Griglia article card (data + autore mono, H3, excerpt).
CTA finale "Vuoi lo stesso risultato nella tua azienda?".

### 12.12 Contatti (`/contatti/`)

H1 "Parliamo del tuo progetto".
Form strutturato: Nome, Azienda, Email, Telefono, Tipo di richiesta (dropdown 12 opzioni), Messaggio, checkbox GDPR.
Blocco contatti diretti (email, telefono, sede).
Statistica "12 persone / 100+ clienti" (unica pagina che la mostra).

---

## 13. Content & Copy

Il copy Agentix è concreto, tecnico ma comprensibile, B2B, orientato al processo e al risultato. Nessun hype.

**Do**

* Verbi operativi: analizzare, costruire, integrare, validare, misurare, migliorare, verificare.
* Struttura: problema → processo → sistema → risultato.
* Numeri verificabili (`-70%`, `+40%`) collegati a un case study reale.
* Frasi corte, un'idea per paragrafo.
* Titoli sotto i 12 → 14 parole.
* Descrizioni sotto le 55 → 70 parole per sezione.

**Don't**

* "Rivoluziona il tuo business."
* "Libera il potenziale dell'AI."
* "AI-powered innovation."
* Superlativi non dimostrabili.
* Buzzword stacking.
* Claim generici senza evidenza.
* Emoji nel copy.

**Convenzioni linguistiche osservate**

* "Software house AI" (identità).
* "AI Agent", "AI Agents" (mai "agente intelligente").
* "GPT aziendale" (minuscolo su "aziendale").
* "MPMI" e "grandi imprese" come segmenti primari.
* "MVP" mai reso in italiano.
* Cliente sempre anonimizzato per settore nei case study.

---

## 14. Motion

Il sito è tecnologico ma sobrio. Animazioni ammesse:

* Transition su hover di bottoni e link: 150 → 200 ms ease-out (background, border, color).
* Marquee logo/integrazioni: scroll orizzontale lento e continuo, pausa opzionale in hover.
* Reveal on scroll: fade + traslazione verticale di 8 → 12 px, durata 400 → 600 ms, easing standard. Mai overshoot.
* Accordion FAQ: espansione altezza 200 → 300 ms.
* Console/log animato: comparsa progressiva delle righe con delay 80 → 150 ms tra righe. Deve sembrare esecuzione reale, non decoro.
* Mega menu open/close: opacity + traslazione 150 ms.

Vietati: parallax pesante, effetti sparkle, cursor trails, morphing SVG decorativo, gradient animati, letter-by-letter typing su body copy.

`prefers-reduced-motion: reduce` deve disabilitare marquee, reveal on scroll, console animation, mantenendo il contenuto leggibile.

---

## 15. Responsive Design

Breakpoints usati sul sito (da verificare contro tailwind.config se presente):

| Nome | Min width |
|---|---|
| Mobile | 0 |
| Tablet | 768 px |
| Laptop | 1024 px |
| Desktop | 1280 px |
| Desktop large | 1440 px |

**Regole per pagina**

* Container 1240 px con padding orizzontale 24 → 32 px su mobile, 48 → 64 px su desktop.
* Hero H1: usa `clamp()` come da scala tipografica. Non sovrascrivere con font-size fissa.
* Grid 4 colonne bordate: 4 → 2 → 1 (desktop → tablet → mobile).
* Grid 3 colonne: 3 → 2 → 1.
* Split 2 colonne asimmetrico: stacking verticale sotto 1024 px.
* Header: mega menu diventa menu accordion mobile a schermo intero, background `#FFFFFF`, tipografia identica.
* Marquee: continua a scorrere anche su mobile, tocca meno loghi per volta.
* Console/blueprint: overflow-x auto con indicatore visivo, oppure ricomposizione verticale.
* CTA: full-width sotto 768 px per Primary dark, secondary outline sotto o accanto.
* Footer: 4 colonne → 2 colonne (tablet) → 1 colonna (mobile), ordine invariato.

Verifica visiva obbligatoria a 1440 / 1280 / 1024 / 768 / 390 px prima di considerare finita una pagina.

---

## 16. SEO & Semantic HTML

Il sito è SEO-critical (posizionamento organico + GEO per AI search). Il design non deve mai sacrificare informazione.

**Regole**

* Un solo `<h1>` per pagina, corrisponde al titolo hero.
* `<h2>` per ogni sezione principale, `<h3>` per sottosezioni.
* Link interni sono `<a href>` reali con testo descrittivo, non `<div onclick>`.
* Struttura semantica: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`.
* Le FAQ usano markup accordion accessibile (button + aria-expanded), NON solo div/JS.
* Il contenuto testuale rilevante è nell'HTML iniziale (SSG/SSR con Astro), non iniettato client-side dopo caricamento.
* Ogni pagina soluzione/servizio ha meta title e meta description dedicati.
* Cross-link tematici alla fine delle pagine (Related solutions, Altri case study, cross-sell servizi).
* Slug URL italiani e descrittivi (`/soluzioni/ai-legale/`, `/portfolio/agente-ai-lead-generation-b2b/`).
* CTA contestuali coerenti (portfolio → soluzione correlata → servizio consulenza → contatti).
* Non introdurre "muri di testo" ma nemmeno pagine minimal vuote: il copy corposo va organizzato in blocchi con titolo, non compresso.

**HTML-first**

* JavaScript migliora l'esperienza, non la abilita.
* Progressive enhancement: interattività opzionale (accordion, filtro chip, marquee) deve degradare a contenuto leggibile.
* Nessun contenuto critico dietro un client component che richiede hydration per essere visibile.

---

## 17. Accessibility

* Contrasto testo/superficie ≥ WCAG AA. `--body` su `--canvas` = 4.5:1 verificato.
* Focus visible su tutti gli elementi interattivi (outline 2 px `#51A2FF`, offset 2 px). Mai `outline: none` senza sostituto.
* Navigazione da tastiera coperta su header, mega menu, dropdown, accordion, form.
* Target minimo 44 × 44 px per elementi cliccabili.
* Semantic HTML come da sezione 16.
* Alt text descrittivo su tutte le immagini di contenuto. Alt vuoto sulle immagini puramente decorative.
* `prefers-reduced-motion` rispettato (vedi sezione 14).
* Form: label esplicite per ogni input, error state con testo visibile, non solo colore.
* Skip link "Vai al contenuto principale" già presente nell'header.

---

## 18. Anti-Generic-AI Rules

Un coding agent che non ha mai visto Agentix tende a produrre design SaaS/AI generico. Prima di generare qualsiasi visual o componente, escludere esplicitamente:

* Gradienti viola/blu, blu/rosa, rainbow.
* Card ovunque, in griglie 3×N, con icona-cerchio + titolo + descrizione ripetuto.
* Radius 20 → 32 px come default.
* Glassmorphism (background blur + trasparenza + bordo bianco).
* Blob organici, sparkles, fasci di luce.
* Robot, cervelli luminosi, atomi, chip decorativi, circuit board casuali.
* Emoji come sostituto delle icone.
* Bottoni pill.
* Immagini stock "team che sorride davanti al laptop".
* Centrare automaticamente ogni sezione.
* Hero con "one word big + gradient text".
* Feature grid "3 card / 4 card" senza contenuto specifico.
* Pattern "3 step con numero grande dentro un cerchio blu".

Prima di introdurre un qualsiasi elemento nuovo, cercare un componente equivalente già presente nel sito. Priorità: reuse → extend → create.

---

## 19. Component Reuse Rule

Regola vincolante:

> Prima di creare un nuovo pattern visivo o componente, cerca nel codice Agentix un componente o layout che risolve lo stesso problema.

Se esiste: usalo così com'è.
Se esiste ma manca una variante: estendilo con una prop, non duplicarlo.
Crea nuovo SOLO se il pattern non ha equivalenti e sarà riutilizzato altrove.

Non introdurre una variante one-off che diventa un nuovo pattern nel design system. Le "eccezioni" del sito (SEO AI con pricing prodotto, CRM AI con demo interattiva, AI4Excellence con badge EQS) sono intenzionali e limitate a quelle pagine. Non generalizzarle.

---

## 20. Do / Don't (checklist rapida)

**DO**

* Usare Geist e JetBrains Mono, e basta.
* Usare il blu `#51A2FF` come highlight, non come colore dominante.
* Mantenere molto whitespace e gerarchie tipografiche nette.
* Rappresentare software e workflow visivamente con console, blueprint, timeline, network.
* Usare le icone stroke ufficiali.
* Riprendere i pattern reali del sito (griglie bordate, marquee, split MPMI/Enterprise, metodo 01 → 04).
* Anonimizzare i clienti nei case study per settore.
* Usare esclusivamente contenuti verificabili sul sito pubblico.
* Mantenere le pagine interne su fondo chiaro.

**DON'T**

* Usare font diversi da Geist e JetBrains Mono.
* Usare gradienti multicolore, viola, verde neon, rainbow.
* Riempire le pagine di card generiche SaaS.
* Trasformare la home in pagina interna o viceversa.
* Introdurre il rail 01 → 08 laterale (non esiste sul sito, era una regola del vecchio brand guide).
* Trasformare tutte le pagine in dark mode (le pagine interne sono chiare).
* Aggiungere nuovi colori, radius, font, componenti senza motivo.
* Inventare metriche o nomi clienti o dati aziendali (team size, anno di fondazione, sedi non pubblicate).
* Usare pagine social come fonte di dati aziendali.
* Replicare fuori contesto l'e-commerce di SEO AI, il pricing tier di GPT Aziendale/CRM AI, il badge EQS di AI4Excellence.
* Aggiungere due H2 quasi identici in sequenza (bug editoriale osservato, NON generalizzare).

---

## 21. Implementation Checklist

Prima di considerare finita una pagina Agentix, un coding agent deve poter rispondere "sì" a tutti i punti:

* Usa i design tokens documentati (color, spacing, radius, shadow, tipografia).
* Usa i componenti già esistenti quando disponibili, senza duplicazioni.
* Il background della pagina è coerente con l'archetipo (chiaro per pagine interne, video per home).
* La gerarchia tipografica è corretta (un solo H1, H2 per sezione, H3 solo dove serve).
* Il container ha larghezza 1240 px con padding coerente con la sezione 5.4.
* Il ritmo verticale delle sezioni segue la scala documentata.
* Non ci sono colori, radius, font, spacing inventati.
* Nessun pattern SaaS/AI generico (card 3×N con icona-cerchio, gradienti, glassmorphism, sparkles).
* I visual software (console, blueprint, network, timeline) seguono lo stile Agentix.
* Nessun cliente reale è nominato nei case study, solo settore.
* La pagina è verificata visivamente a 1440, 1280, 1024, 768, 390 px.
* Il contenuto testuale critico è nell'HTML iniziale (SSG/SSR).
* La navigazione da tastiera funziona su header, dropdown, accordion, form.
* Focus visible è presente su tutti gli interattivi.
* Ogni sezione ha una sola tesi e una CTA chiara (se serve).
* CTA finale usa uno dei formulari ricorrenti già documentati (sezione 10.6).
* Header e footer sono quelli globali, non versioni custom.
* Cross-link contestuali sono presenti (related solutions/services, altri case study).
* Meta title, meta description, slug URL sono coerenti con i verticali esistenti.

---

## 22. Governance & Fonti

* Fonte primaria: `https://agentixai-newwebdev-august.vercel.app/` (e alias produzione `www.agentix.it`).
* Foglio stile pubblico corrente: `/_astro/Layout.<hash>.css` (hash content-based, cambia ad ogni build).
* Google Fonts: `https://fonts.google.com/specimen/Geist`, `https://fonts.google.com/specimen/JetBrains+Mono`.
* Asset logo: `images/agentix-logo-icon.png`.
* Video hero home: `videos/agentix-hero-loop.mp4`.
* Clienti mostrati sul sito (usare solo questi): in2it, Patchwork, Confartigianato Bergamo, Silken, Olympia, Fratus Pavimentazioni, Fondazione Clerici.
* Sistemi integrabili citati sul sito: SAP, Microsoft Dynamics, Zucchetti, TeamSystem, Salesforce, HubSpot, Shopify, WooCommerce, Excel, Google Workspace, Microsoft 365, SharePoint, Slack, Microsoft Teams, database e strumenti interni.
* Qualsiasi dato non presente sul sito deve essere richiesto al team Agentix prima della pubblicazione.

---

## Appendice A. Inconsistenze rilevate sul sito (NON promosse a regole)

Note per il team Agentix, non regole di design system. Da valutare come bug editoriali/QA sul sito, non da replicare.

1. **`/servizi/sviluppo-software-ai/`**: due H2 quasi identici in sequenza ("Le fasi di un progetto di sviluppo software AI" + "Le fasi di un progetto"). Regola nel design system: un solo H2 per sezione.
2. **`/servizi/assessment-ai/`**: due H2 FAQ ravvicinati ("Domande frequenti" + "Domande sull'Assessment AI"). Regola: un solo H2 per la sezione FAQ.
3. **`/soluzioni/quote-ai/`**: il set di integrazioni mostrato (Zoom, Meet, Teams, Notion, LinkedIn) sembra riciclato da un template "content studio / meeting-to-content" e non allineato al verticale preventivi. Da verificare.
4. **`/soluzioni/seo-ai/`**: unica pagina con CTA di acquisto diretto ("Acquista Standard" €390/anno, "Acquista Pro Biennale" €580/2 anni) e struttura da landing prodotto. Regola: NON generalizzare a nessun'altra pagina soluzione.
5. **`/soluzioni/integrazione-ai/`** e **`/soluzioni/quote-ai/`**: uniche soluzioni senza CTA nell'hero. Da valutare se allineare al pattern standard (Hero con 1 → 2 CTA).
6. **`/sitemap.xml`**: risponde 404. Andrebbe generato per SEO tecnico.
7. **URL non ovvi**: About è `/software-house-bergamo/` (non `/chi-siamo/`), AI Act è `/servizi/ai-act-compliance/` (non `/servizi/ai-act-gdpr/`). Se si aggiunge una redirect da URL "attesi" a quelli reali, migliora la scopribilità.
8. **Statistica "12 persone / 100+ clienti"**: appare solo su `/contatti/`. Se è un dato consolidato, sarebbe coerente anche su `/software-house-bergamo/`. Da decidere lato brand.
9. Bundle CSS `/_astro/Layout._oJ_usPY.css` (hash citato nel vecchio brand guide) NON è più il path corrente. È normale (content hash) ma il documento va aggiornato al nuovo hash quando si collega il repo.
