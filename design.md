# DESIGN.md — ProtocolGenome

## Design Identity

**Style:** Research Genome Atlas
**Inspiration:** Messari / Artemis
**Tone:** Research-first, protocol-dense, high-signal. Stone background, blue-violet charts, warm alerts.

---

## Color System

### Semantic Roles

| Role | Value | Usage |
|------|-------|-------|
| Primary | `#4338CA` | CTAs, active states, key UI elements |
| Secondary | `#6366F1` | Supporting elements, secondary buttons |
| Accent | `#F59E0B` | Highlights, notifications, badges |
| Background | `#0C111D` | Page background |
| Surface | `#151B28` | Cards, panels, elevated elements |
| Text | `#F8FAFC` | Primary text |
| Muted | `#94A3B8` | Secondary text, placeholders, borders |

### Status Colors

| Status | Color | Usage |
|--------|-------|-------|
| Success | `#10B981` | Confirmations, positive metrics |
| Warning | `#F59E0B` | Caution states, pending items |
| Error | `#EF4444` | Errors, critical alerts, failures |
| Info | `#3B82F6` | Informational, neutral highlights |

---

## Typography

### Font Stack

| Role | Font | Fallback |
|------|------|----------|
| Headings | Inter | system-ui, sans-serif |
| Body | Inter | system-ui, sans-serif |
| Monospace | JetBrains Mono | monospace |

### Type Scale

| Level | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| Display | 48px / 3rem | 700 | 1.1 | Hero sections |
| H1 | 36px / 2.25rem | 700 | 1.2 | Page titles |
| H2 | 28px / 1.75rem | 600 | 1.3 | Section headers |
| H3 | 22px / 1.375rem | 600 | 1.4 | Card titles |
| H4 | 18px / 1.125rem | 500 | 1.4 | Subsections |
| Body | 16px / 1rem | 400 | 1.6 | Paragraphs |
| Small | 14px / 0.875rem | 400 | 1.5 | Captions, labels |
| Tiny | 12px / 0.75rem | 500 | 1.4 | Badges, tags |

---

## Spacing

### Base Unit: 4px

| Token | Value | Usage |
|-------|-------|-------|
| xs | 4px | Tight gaps, icon padding |
| sm | 8px | Inline spacing, small gaps |
| md | 16px | Component padding, card gaps |
| lg | 24px | Section spacing |
| xl | 32px | Major section gaps |
| 2xl | 48px | Page section separation |
| 3xl | 64px | Hero spacing |

### Layout Rhythm
- Card padding: 24px
- Card gap: 16px
- Section gap: 48px
- Page margin: 24px (mobile) / 48px (desktop)
- Max content width: 1280px

---

## Components

### Cards
```css
.card { background: #151B28; border: 1px solid rgba(255,255,255,0.08); border-radius: 12px; padding: 24px; transition: all 0.2s ease; }
.card:hover { border-color: #4338CA40; box-shadow: 0 4px 12px rgba(0,0,0,0.18); }
```

### Buttons
```css
.btn-primary { background: #4338CA; color: #FFFFFF; padding: 10px 20px; border-radius: 8px; font-weight: 500; font-size: 14px; transition: opacity 0.15s; }
.btn-secondary { background: transparent; color: #F8FAFC; border: 1px solid #94A3B840; padding: 10px 20px; border-radius: 8px; }
```

### Data Tables
```css
.table { width: 100%; border-collapse: collapse; }
.table th { text-align: left; padding: 12px 16px; font-size: 12px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; color: #94A3B8; border-bottom: 1px solid #94A3B820; }
.table td { padding: 12px 16px; font-size: 14px; border-bottom: 1px solid #94A3B810; }
```

### Badges / Tags
```css
.badge { display: inline-flex; align-items: center; padding: 2px 8px; border-radius: 9999px; font-size: 12px; font-weight: 500; }
.badge-success { background: #10B98120; color: #10B981; }
.badge-warning { background: #F59E0B20; color: #F59E0B; }
.badge-error { background: #EF444420; color: #EF4444; }
.badge-info { background: #3B82F620; color: #3B82F6; }
```

### Charts / Data Visualization
- Primary data line: `#4338CA`
- Secondary data line: `#F59E0B`
- Grid lines: `#94A3B815`
- Axis labels: `#94A3B8`
- Tooltip background: `#151B28`
- Chart area fill: `#4338CA10`

---

## Layout

### Page Structure
```
+---------------------------------------------+
|  Sidebar (240px)  |  Main Content           |
|  Logo             |  Page Header            |
|  Navigation       |  Content Area           |
|  Agent Status     |  Cards, tables, charts  |
|  Settings         |  Footer / Status Bar    |
+---------------------------------------------+
```

### Responsive Breakpoints
| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile | <768px | Single column, bottom nav |
| Tablet | 768-1024px | Collapsed sidebar |
| Desktop | 1024-1440px | Full sidebar + content |
| Wide | >1440px | Sidebar + content + panel |

---

## Pages

### 1. Launch Feed
### 2. Genome Cards
### 3. Tokenomics Map
### 4. Risk Matrix
### 5. Research Memos

---

## Motion & Animation

| Element | Duration | Easing | Property |
|---------|----------|--------|----------|
| Hover states | 150ms | ease-out | opacity, border-color |
| Card transitions | 200ms | ease | transform, box-shadow |
| Page transitions | 300ms | ease-in-out | opacity |
| Data updates | 400ms | ease-out | color, background |
| Loading skeleton | 1.5s | linear | opacity (pulse) |

---

## Accessibility

- Minimum contrast ratio: 4.5:1 (text), 3:1 (large text, UI components)
- Keyboard navigation on all primary actions
- Visible focus rings for buttons, links, and table rows
- Tables and charts require text summaries for critical states
- Motion should respect reduced-motion preference
